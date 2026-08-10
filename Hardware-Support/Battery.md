---
title: Battery
---
# Hardware
In this section, we will use the [UPS HAT (B) for Raspberry Pi from Waveshare](https://www.waveshare.com/wiki/UPS_HAT).
![image](uploads/18983261478cc9d877bafaedd901e0fc/image.png){width=800 height=600}

This module has some limitations:
1. It doesn't have any GPIO to notify the charge/discharge.
2. It uses 2 18650 batteries to power the rpi4.
3. It is only charged through an adapter.
4. The communication will be handled via I2C1 to get the voltage, current, and power.

# Software
## The health HAL
GloDroid uses the example health service by default:
```bash
ifeq ($(GD_NO_DEFAULT_HEALTH),)
PRODUCT_PACKAGES += \
    android.hardware.health-service.example \
    android.hardware.health-service.example_recovery \

endif
```

## [Kernel Interfaces](https://source.android.com/docs/core/perf/health/implementation-2-1#kernel)
The healthd daemon and the default implementation android.hardware.health@2.0-impl-2.1 access the following kernel interfaces to retrieve battery information:
- /sys/class/power_supply/*/capacity_level (added in Health 2.1)
- /sys/class/power_supply/*/capacity
- /sys/class/power_supply/*/charge_counter
- /sys/class/power_supply/*/charge_full
- /sys/class/power_supply/*/charge_full_design (added in Health 2.1)
- /sys/class/power_supply/*/current_avg
- /sys/class/power_supply/*/current_max
- /sys/class/power_supply/*/current_now
- /sys/class/power_supply/*/cycle_count
- /sys/class/power_supply/*/health
- /sys/class/power_supply/*/online
- /sys/class/power_supply/*/present
- /sys/class/power_supply/*/status
- /sys/class/power_supply/*/technology
- /sys/class/power_supply/*/temp
- /sys/class/power_supply/*/time_to_full_now (added in Health 2.1)
- /sys/class/power_supply/*/type
- /sys/class/power_supply/*/voltage_max
- /sys/class/power_supply/*/voltage_now

2 upstream drivers can talk to the INA219:
- SENSORS_INA2XX: hwmon driver, exposes readings under /sys/class/hwmon
- INA2XX_ADC: IIO driver, exposes readings under /sys/bus/iio/devices/

Neither of them exposes anything under /sys/class/power_supply/, which is what the Android health HAL actually reads from. So we have two options:
1. Use android.hardware.health-service.example and write a new driver that consumes one of the drivers above and exposes power_supply properties.
2. Keep the original INA219 driver as-is and write a custom health service instead.

We go with option 1.

Our driver (ups_hat) is a consumer, not a register-level driver: it does not talk to the INA219 over I2C at all. All register access, calibration, and math-overflow handling is the responsibility of the upstream INA2XX_ADC (IIO) driver; our driver only reads the two processed IIO channels it exposes (bus voltage, current) via the standard IIO consumer API (iio_channel_get() / iio_read_channel_processed()), and turns them into power_supply properties (capacity, status, AC online) that the health HAL understands.

```txt

┌─────────────────────────────┐
│  ups_hat power_supply driver│  ← handle: read IIO, calculate capacity,
│  (our new driver)           │     debounce, status, calibrate R_in
└──────────────^──────────────┘
               │
               │ IIO channel (voltage, current)
┌─────────────────────────────┐
│  ina2xx-adc (IIO, upstream) │  ← handle I2C, calibration, read registers
│  compatible = "ti,ina219"   │
└─────────────────────────────┘
```

Because our driver only depends on the generic IIO consumer API, it isn't tied to the INA219 specifically — any IIO provider exposing a compatible voltage/current channel pair would work without changing the driver, only the device tree wiring. In other words, it can be extended to other ICs and maintained easily.

### Kernel source code
Driver location: [drivers/power/supply/ups_hat.c](https://gitlab.com/glodroid_platform/kernel/glodroid-broadcom/-/blob/glodroid-a17/drivers/power/supply/ups_hat.c?ref_type=heads)

#### The Flow
```mermaid
flowchart TD
    Start(["Timer fires<br/>ups_hat_poll_work()"]) --> Sample["ups_hat_get_avg()<br/>read N IIO samples, average vbus/curr"]
    Sample --> Lock["mutex_lock"]

    Lock --> DetStatus{"Classify curr vs thresholds"}
    DetStatus -->|"curr < discharge_thresh"| RawDischarging["raw_status = DISCHARGING"]
    DetStatus -->|"curr > charge_thresh"| FullCheck{"capacity >= full_level_percent?"}
    FullCheck -->|yes| RawFull["raw_status = FULL"]
    FullCheck -->|no| RawCharging["raw_status = CHARGING"]
    DetStatus -->|"in between"| Intermediate["intermediate current<br/>(only resolved specially<br/>on the very first boot read)"]

    RawDischarging --> CheckChange
    RawFull --> CheckChange
    RawCharging --> CheckChange
    Intermediate --> CheckChange

    CheckChange{"raw_status != status<br/>AND already initialized?"}

    CheckChange -->|"no: steady state<br/>or first-ever call"| NoChange["debounce_count = 0<br/>next_timeout = poll_normal_ms<br/><br/>refresh last_stable_v/i baseline<br/>(bounds R_in calibration's<br/>SOC-drift exposure to ~1 tick)"]

    CheckChange -->|"yes: a transition<br/>is happening"| MatchTarget{"raw_status ==<br/>target_status?"}

    MatchTarget -->|"no: brand new<br/>direction of change"| FirstChange["target_status = raw_status<br/>debounce_count = 1<br/>next_timeout = poll_fast_ms"]

    MatchTarget -->|"yes: same direction<br/>as last tick"| IncCount["debounce_count++"]
    IncCount --> ReachedMax{"debounce_count >=<br/>debounce_max?"}
    ReachedMax -->|"not yet"| StillConfirm["still confirming<br/>next_timeout = poll_fast_ms"]

    ReachedMax -->|"yes: CONFIRMED"| Confirm["status = raw_status<br/>(transition accepted)"]

    Confirm --> CalibGate{"status != FULL?"}
    CalibGate -->|yes| CalibDelta["delta_v = vbus - last_stable_v<br/>delta_i = curr - last_stable_i"]
    CalibGate -->|no, skip| UpdateAC

    CalibDelta --> SameSign{"delta_i != 0 AND<br/>delta_v, delta_i same sign?"}
    SameSign -->|"no: noise"| LogNoise["log 'cannot calibrate, noise'"]
    SameSign -->|yes| CalcRin["raw_r_in = |delta_v| * 1000 / |delta_i|<br/>clamp to [r_in_min, r_in_max]<br/><br/>fold into single running average:<br/>r_in += (raw_r_in - r_in) / (samples+1)"]

    CalcRin --> UpdateAC
    LogNoise --> UpdateAC

    UpdateAC["is_ac_online = 1 if CHARGING/FULL else 0"] --> ResetDebounce["debounce_count = 0<br/>next_timeout = poll_normal_ms"]

    NoChange --> UpdateCapacity
    StillConfirm --> UpdateCapacity
    FirstChange --> UpdateCapacity
    ResetDebounce --> UpdateCapacity

    UpdateCapacity["ups_hat_battery_update_data()"]
    UpdateCapacity --> IsDebouncing{"is_debouncing?"}
    IsDebouncing -->|"yes"| FreezeCap["freeze capacity as-is<br/>(mid-transition, not settled yet)"]
    IsDebouncing -->|"no"| ComputeVreal["v_real = vbus - curr * r_in / 1000"]

    ComputeVreal --> RawCap["raw_capacity =<br/>linear map of v_real onto<br/>[voltage_min_mv, voltage_max_mv] -> 0-100%"]
    RawCap --> Clamp0100["clamp raw_capacity to [0, 100]"]
    Clamp0100 --> Hysteresis{"AC online & raw < capacity?<br/>OR AC offline & raw > capacity?"}
    Hysteresis -->|"yes: wrong direction,<br/>likely noise"| FreezeToOld["raw_capacity = current capacity<br/>(reject the move)"]
    Hysteresis -->|"no: legitimate move"| StepSmooth["step capacity toward raw_capacity<br/>by at most capacity_step<br/>(no overshoot)"]
    FreezeToOld --> StepSmooth

    StepSmooth --> Unlock["mutex_unlock"]
    FreezeCap --> Unlock

    Unlock --> NotifyCheck{"status, capacity, or<br/>is_ac_online changed?"}
    NotifyCheck -->|yes| PowerChanged["power_supply_changed(BAT0)<br/>power_supply_changed(AC)<br/>pm_wakeup_event() if status changed"]
    NotifyCheck -->|no| Reschedule
    PowerChanged --> Reschedule

    Reschedule["schedule_delayed_work(next_timeout)"] --> End(["wait for next tick"])
```

Add to [drivers/power/supply/Kconfig](https://gitlab.com/glodroid_platform/kernel/glodroid-broadcom/-/blob/glodroid-a17/drivers/power/supply/Kconfig?ref_type=heads#L93)
```kconfig
config UPS_HAT_INA219
    tristate "Raspberry Pi 4 UPS HAT (INA219) Battery Driver"
    depends on IIO && POWER_SUPPLY && OF
    help
      Say Y here to enable support for the INA219-based UPS HAT on
      Raspberry Pi 4. This driver consumes bus-voltage and current
      readings via the IIO consumer API (io-channels in devicetree)
      rather than talking to the INA219 directly over I2C, and exposes
      "BAT0" and "AC" power_supply devices with battery capacity and
      AC charging status, suitable for the Android power_supply
      framework / Health Service.

      This driver requires an INA219 IIO provider such as
      CONFIG_INA2XX_ADC to be enabled separately and wired up via
      devicetree io-channels; enabling this option alone does not
      configure or probe the sensor itself.

      Most timing, calibration, and threshold parameters (polling
      intervals, debounce count, capacity smoothing rate, internal-
      resistance bounds, charge/discharge current thresholds, voltage
      range, full-level threshold) are configurable per-board via
      devicetree properties, with sane built-in defaults if omitted.

      To compile this driver as a module, choose M here: the module
      will be called ups_hat.
```
Add to [drivers/power/supply/Makefile](https://gitlab.com/glodroid_platform/kernel/glodroid-broadcom/-/blob/glodroid-a17/drivers/power/supply/Makefile?ref_type=heads#L21)
```mk
obj-$(CONFIG_UPS_HAT_INA219) += ups_hat.o
```
Enable kernel config in kernel fragment:
```mk
CONFIG_INA2XX_ADC=y
CONFIG_UPS_HAT_INA219=y

# IMPORTANT: SENSORS_INA2XX (the hwmon driver for the same chip) MUST be
# disabled. INA2XX_ADC has "depends on !SENSORS_INA2XX" in its Kconfig,
# so if SENSORS_INA2XX=y, INA2XX_ADC silently disappears from
# menuconfig with no error message, and /sys/bus/iio/devices/ will stay
# empty even though everything else looks fine. If you ever see hwmonN
# with name "ina2xx" claiming the chip instead of an iio:deviceN
# appearing, this is why.
CONFIG_SENSORS_INA2XX=n
```

### Device tree overlay
We also add a device tree overlay that lets most of the driver's timing, calibration, and threshold parameters be tuned per-board instead of being hardcoded, with sane defaults if the properties are omitted.

Location: [arch/arm/boot/dts/overlays/ups-hat-overlay.dts](https://gitlab.com/glodroid_platform/kernel/glodroid-broadcom/-/blob/glodroid-a17/arch/arm/boot/dts/overlays/ups-hat-overlay.dts?ref_type=heads#L1). The filename must be consistent across the source file, the overlays Makefile, and config.txt below — a mismatch here is a common source of "overlay not found" failures.
```dts
/dts-v1/;
/plugin/;

#include <dt-bindings/interrupt-controller/irq.h>

/ {
    compatible = "brcm,bcm2711", "brcm,bcm2837", "brcm,bcm2835";

    /* ---------------------------------------------------------
     * Fragment 0: enable the I2C bus the sensor sits on
     * (i2c1 = the usual I2C header pins on Raspberry Pi 40-pin GPIO)
     * --------------------------------------------------------- */
    fragment@0 {
        target = <&i2c1>;
        __overlay__ {
            #address-cells = <1>;
            #size-cells = <0>;
            status = "okay";

            /* ---------------------------------------------
             * INA219 sensor node.
             * Bound by the upstream ina2xx-adc IIO driver
             * (compatible "ti,ina219"), NOT by our own driver.
             * --------------------------------------------- */
            ina219: power-monitor@42 {
                compatible = "ti,ina219";
                reg = <0x42>;

                /* Required for this node to act as an io-channels
                 * provider (consumed via io-channels = <&ina219 N>).
                 * The IIO consumer core cannot resolve the channel
                 * phandle without it -- see kernel commit
                 * "dt-bindings: hwmon: ina2xx: Describe #io-channel-cells
                 * property". Value <1> because each reference takes
                 * exactly one cell (the channel index). */
                #io-channel-cells = <1>;

                /* Shunt resistor on the Waveshare UPS HAT is 0.1 ohm.
                 * Value is in micro-ohms: 0.1 ohm = 100000 uOhm. */
                shunt-resistor = <100000>;

                status = "okay";
            };
        };
    };

    /* ---------------------------------------------------------
     * Fragment 1: our power_supply consumer node.
     * Placed at the root ("/") so it is picked up as a platform
     * device by the standard of_platform_populate() walk, the
     * same way most simple non-bus platform nodes are.
     * --------------------------------------------------------- */
    fragment@1 {
        target-path = "/";
        __overlay__ {
            ups_hat: ups-hat {
                compatible = "waveshare,ups-hat";

                /* INA219 IIO channel table (drivers/iio/adc/ina2xx-adc.c):
                 *   0 = shunt voltage (mV drop across the shunt resistor,
                 *       NOT the pack voltage -- do not use this for
                 *       battery voltage!)
                 *   1 = bus voltage   (the actual pack voltage, ~7-8V here)
                 *   2 = power
                 *   3 = current
                 *   4 = timestamp
                 * We need indices 1 (bus voltage) and 3 (current).
                 */
                io-channels = <&ina219 1>, <&ina219 3>;
                io-channel-names = "voltage", "current";

                /* --- Optional tunables, all have sane defaults in the
                 * driver if omitted (see ups_hat.c) --- */

                /* Normal polling interval once state is stable (ms). */
                waveshare,poll-normal-ms = <3000>;

                /* Fast polling interval while confirming a status
                 * transition (ms) -- reduces the debounce settling time. */
                waveshare,poll-fast-ms = <200>;

                /* Number of consecutive fast-poll samples that must agree
                 * on the new status before it's accepted (debounce). */
                waveshare,debounce-count = <5>;

                /* Number of raw IIO samples averaged per polling cycle. */
                waveshare,sample-count = <5>;

                /* Max percentage-points the reported capacity is allowed
                 * to move per normal-poll tick, to avoid sudden jumps in
                 * the reported battery percentage. Note this interacts
                 * with poll-normal-ms: convergence speed to the true
                 * value is roughly (capacity-step-percent / poll-normal-ms).
                 * If you raise poll-normal-ms a lot, consider raising this
                 * too, or capacity will take much longer to catch up. */
                waveshare,capacity-step-percent = <1>;

                /* Capacity percentage above which the battery is reported
                 * as FULL instead of CHARGING while current is positive. */
                waveshare,full-level-percent = <95>;

                /* Duration (ms) the wakeup source is held after a
                 * plug/unplug transition, to give userspace time to wake
                 * the screen and react before the system can re-suspend. */
                waveshare,wakeup-ms = <3000>;

                /* Bounds (mOhm) the auto-calibrated internal-resistance
                 * estimate is clamped to, and the initial guess used
                 * before the first calibration completes. init must lie
                 * within [min, max] -- if not, the driver reverts to
                 * built-in defaults with a dmesg warning. */
                waveshare,r-in-min-mohm = <20>;
                waveshare,r-in-max-mohm = <500>;
                waveshare,r-in-init-mohm = <250>;

                /* Number of charge/discharge transitions averaged into
                 * the running R_in estimate before older samples start
                 * being displaced (see driver comment on running average). */
                waveshare,calib-max-samples = <8>;

                /* Current thresholds (mA) used to classify charging vs
                 * discharging vs "intermediate" state. Charging threshold
                 * must be positive, discharging threshold must be
                 * negative -- values are clamped and a default reused
                 * otherwise. */
                waveshare,current-threshold-charging-ma = <30>;
                waveshare,current-threshold-discharging-ma = <(-10)>;

                /* Voltage range (mV) mapped to 0-100% capacity. Must
                 * match your actual pack chemistry/cell-count -- these
                 * defaults are for a 2S Li-ion pack. voltage-max-mv must
                 * be greater than voltage-min-mv or both revert to
                 * defaults with a dmesg warning. */
                waveshare,voltage-max-mv = <8200>;
                waveshare,voltage-min-mv = <7400>;

                /* Cosmetic strings exposed via POWER_SUPPLY_PROP_MANUFACTURER
                 * / POWER_SUPPLY_PROP_MODEL_NAME. Purely informational. */
                waveshare,manufacturer = "Waveshare_TI";
                waveshare,model-name = "UPS_HAT_INA219";

                status = "okay";
            };
        };
    };
};
```
Add the following line to the end of [arch/arm/boot/dts/overlays/Makefile](https://gitlab.com/glodroid_platform/kernel/glodroid-broadcom/-/blob/glodroid-a17/arch/arm/boot/dts/overlays/Makefile?ref_type=heads#L264) to include this device tree overlay.
```mk
ups-hat-overlay.dtbo \
```
Declare this overlay in config.txt to load this driver.
```txt
dtoverlay=ups-hat
```

### Android framework
We also want the device to wake up the screen when the adapter is plugged/unplugged. Enable this in overlays/core/res/values/config.xml:
```xml
    <!-- If this is true, the screen will come on when you unplug usb/power/whatever. -->
    <bool name="config_unplugTurnsOnScreen">true</bool>
```

### Build and test

