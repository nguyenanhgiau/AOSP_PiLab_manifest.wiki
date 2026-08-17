---
title: 1 Buttons & LEDs
---
# Buttons:
- Power button: gpio_21
- Volume Up button: gpio_20
- Volume Down button: gpio_16
- Ext button: reserved: gpio_26
![image](uploads/da5dbbd87d8d8d425f0e960f7c018f2a/image.png){width=864 height=600}
1. Add your new buttons to config.txt
```mk
# buttons
dtoverlay=gpio-key,gpio=21,active_low=1,gpio_pull=up,keycode=116,label="POWER"
dtoverlay=gpio-key,gpio=20,active_low=1,gpio_pull=up,keycode=115,label="VOLUME_UP"
dtoverlay=gpio-key,gpio=16,active_low=1,gpio_pull=up,keycode=114,label="VOLUME_DOWN"
dtoverlay=gpio-key,gpio=26,active_low=1,gpio_pull=up,keycode=249,label="EXTEND"
```
2. Build, flash, and check
```bash
adb root
adb shell
cat /sys/class/input/input*/name
```
Expect to see the name of our buttons.

Beside to execute the normal function, these buttons also allow us to enter fastboot or recovery mode during boot.
- To enter fastboot mode: Reboot your device (or power it on), then press and hold the volume down button until the fastboot menu is displayed.
- Do the same to enter recovery mode, but with the volume up button.

Note: Since you have declared these physical buttons, you can move around in the fastboot/recovery menu with these buttons.

# LEDs:
## Hardware
- Notification: gpio_12
- Battery: gpio_13
- Backlight: It was controlled by the panel via sysfs: /sys/class/backlight/*/brightness

## Software:
Light HAL: android.hardware.light-service.rpi

