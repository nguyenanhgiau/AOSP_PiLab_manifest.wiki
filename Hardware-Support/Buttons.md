---
title: Buttons & LEDs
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
3. Press the push button


# LEDs:
- Notification: gpio_12
- Battery: gpio_13