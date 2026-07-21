---
title: Battery
---
# Hardware
In this section, we will use the [UPS HAT from Waveshare](https://www.waveshare.com/wiki/UPS_HAT).
This module has some limitations:
1. It doesn't have any GPIO to notify the charge/discharge.
2. It uses 2 18650 batteries to power the rpi4.
3. It is only charged through an adapter.
4. The communication will be handled via I2C1 (voltage, current, and power).


# Software
GloDroid uses the example health service by default:
```bash
ifeq ($(GD_NO_DEFAULT_HEALTH),)
PRODUCT_PACKAGES += \
    android.hardware.health-service.example \
    android.hardware.health-service.example_recovery \

endif
```

## [Kernel Interfaces](https://source.android.com/docs/core/perf/health/implementation-2-1#kernel)
There is a driver for INA219 in the Android Kernel, but it just exposes its properties through /sys/class/hwmon/ instead of /sys/class/power_supply/.
So, we have some options:
1. Use the android.hardware.health-service.example and develop a new driver for INA219 to expose via /sys/class/power_supply
2. Use the original INA219 driver and develop a new health service.

In this instruction, we will go with the first one.

This driver is a combination of the test_power driver and the ina2xx driver; we will refer to the test_power driver to copy its skeleton and the ina2xx driver to read/write the registers.

We also add a device tree overlay to dynamically configure the parameters of this driver.

### Kernel source code
Enable kernel config in kernel fragment:
```mk
CONFIG_HWMON=y
CONFIG_SENSORS_INA2XX=y
```

### Device tree overlay
Add a device tree overlay to arch/arm64/boot/dts/overlays/ina219-ups-overlay.dts
```mk
/dts-v1/;
/plugin/;

/ {
    compatible = "brcm,bcm2711";

    fragment@0 {
        target = <&i2c1>;
        __overlay__ {
            #address-cells = <1>;
            #size-cells = <0>;
            status = "okay";

            ups_sensor: ina219@42 {
                compatible = "ti,ina219";
                reg = <0x42>;
                shunt-resistor = <10000>; /* Value in micro-ohms (e.g., 10000 uOhm = 0.01 Ohm R100) */
            };
        };
    };
};
```
Modify arch/arm64/boot/dts/overlays/Makefile to include this device tree overlay.
```mk
ina219-ups.dtbo \
```
Add this overlay to config.txt
```mk
dtoverlay=ina219-ups
```
### Build and test

