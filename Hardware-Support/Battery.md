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
There are 2 drivers for INA219 in the Android Kernel:
- SENSORS_INA2XX: exposes its capabilities in /sys/class/hwmon
- INA2XX_ADC: shows its properties in /sys/bus/iio/devices/
However, it does not expose the properties in /sys/class/power_supply/.
Therefore, we have some options:
1. Use the android.hardware.health-service.example and develop a new driver for INA219 to expose via /sys/class/power_supply
2. Use the original INA219 driver and develop a new health service.

In this instruction, we will go with the first one.

This driver will leverage the INA2XX_ADC driver and is a combination of the test_power driver and the ina2xx driver; we will refer to the test_power driver to copy its skeleton and the ina2xx driver to read/write the registers.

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

We also add a device tree overlay to dynamically configure the parameters of this driver.

### Kernel source code
Enable kernel config in kernel fragment:
```mk
CONFIG_INA2XX_ADC=y
CONFIG_UPS_HAT_INA219=y
```

### Device tree overlay
Add a device tree overlay to arch/arm64/boot/dts/overlays/ups-hat-overlay.dts
```mk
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
```mk
dtoverlay=ups-hat
```

### Android framework
We also need to wake up the device when unplugging or plugging in an adapter, right?
If so, this configuration should be enabled to do that in overlays/core/res/values/config.xml:
```xml
    <!-- If this is true, the screen will come on when you unplug usb/power/whatever. -->
    <bool name="config_unplugTurnsOnScreen">true</bool>
```

### Build and test

