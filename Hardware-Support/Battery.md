---
title: Battery
---
# Hardware
In this section, we will use the [UPS HAT from Waveshare](https://www.waveshare.com/wiki/UPS_HAT).
![image](uploads/18983261478cc9d877bafaedd901e0fc/image.png){width=800 height=600}

This module has some limitations:
1. It doesn't have any GPIO to notify the charge/discharge.
2. It uses 2 18650 batteries to power the rpi4.
3. It is only charged through an adapter.
4. The communication will be handled via I2C1 to get the voltage, current, and power.
5. Because the board is powered through the GPIO header rather than the USB-C port, the USB-C port has no VBUS/ID signal wired to the dwc2 controller (this is a known RPi4 hardware limitation, not specific to this HAT — see [USB Gadget Mode]). As a result, ADB over USB-C is unreliable unless dr_mode=peripheral is forced (see Android framework below); without it, whether ADB comes up depends on the order in which power and the USB cable are connected.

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
There are 2 upstream drivers that can talk to the INA219:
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

Because our driver only depends on the generic IIO consumer API, it isn't tied to the INA219 specifically — any IIO provider exposing a compatible voltage/current channel pair would work without changing the driver, only the device tree wiring.

We also add a device tree overlay that lets most of the driver's timing, calibration, and threshold parameters be tuned per-board instead of being hardcoded, with sane defaults if the properties are omitted.

### Kernel source code
Driver location: drivers/power/supply/ups_hat.c

Add to drivers/power/supply/Kconfig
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
Add to drivers/power/supply/Makefile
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
Add a device tree overlay to arch/arm64/boot/dts/overlays/ups-hat-overlay.dts. The filename must be consistent across the source file, the overlays Makefile, and config.txt below — a mismatch here is a common source of "overlay not found" failures.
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
                 * driver if omitted (see ups_hat_power_supply.c) --- */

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
                waveshare,r-in-max-mohm = <250>;
                waveshare,r-in-init-mohm = <50>;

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
Modify arch/arm64/boot/dts/overlays/Makefile to include this device tree overlay.
```mk
ups-hat-overlay.dtbo \
```
Add this overlay to config.txt
```txt
dtoverlay=ups-hat
```

### Android framework
We also want the device to wake up the screen when the adapter is plugged/unplugged. Enable this in overlays/core/res/values/config.xml:
```xml
    <!-- If this is true, the screen will come on when you unplug usb/power/whatever. -->
    <bool name="config_unplugTurnsOnScreen">true</bool>
```
### USB Gadget Mode

Because this board is powered through the GPIO header rather than the USB-C port (see hardware limitation #5 above), ADB over the USB-C port can be unreliable depending on the order in which power and the USB cable are connected. This is a Raspberry Pi 4 hardware limitation, unrelated to the UPS HAT itself: the USB-C port's dwc2 controller has no ID pin routed to it, so it cannot dynamically detect host vs. device role at runtime the way a real Android phone (with a Type-C port controller chip) does — the role is effectively decided once, at driver init time, based on whatever signal is present at that moment.

Fix: force the controller into device/peripheral mode unconditionally, so it no longer depends on any detection at all. In config.txt:
```txt
dtoverlay=dwc2,dr_mode=peripheral
```
With this, ADB works over USB-C regardless of whether power was applied before or after the cable was plugged in, since there is no longer a role-detection step for that ordering to affect. The tradeoff is that the USB-C port can no longer act as a host (e.g. plugging in a USB mouse/ keyboard/drive directly into it will not work) — acceptable for a board that is powered separately and only uses USB-C for data/ADB.

### Build and test
