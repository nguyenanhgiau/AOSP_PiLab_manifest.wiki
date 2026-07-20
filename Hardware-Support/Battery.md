---
title: Battery
---
# Hardware
In this section, we will use the [UPS HAT from Waveshare](https://www.waveshare.com/wiki/UPS_HAT).
This module has some limitations:
1. It doesn't have any GPIO to notify the charge/discharge.
2. It uses 2 18650 batteries to power the rpi4.
3. It is only charged through an adapter.


# Glodroid
GloDroid use the example health service by default:
```bash
ifeq ($(GD_NO_DEFAULT_HEALTH),)
PRODUCT_PACKAGES += \
    android.hardware.health-service.example \
    android.hardware.health-service.example_recovery \

endif
```
To use your own health service, you need to declare:
```mk
GD_NO_DEFAULT_HEALTH := true
PRODUCT_PACKAGES += \
    com.android.hardware.health.rpi # replace this service with your
```
In this example, I take the health service from raspberry-vanilla, which is hard-code almost all properties.

# Kernel
Enable kernel config in kernel fragment:
```mk
CONFIG_HWMON=y
CONFIG_SENSORS_INA2XX=y
```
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
