---
title: Buttons & LEDs
---
# Buttons:
- Power button: gpio_21
- Volume Up button: gpio_20
- Volume Down button: gpio_16
- Alt button: reserved: gpio_26

1. Add your new buttons to config.txt
```mk
# buttons
#dtoverlay=gpio-key,gpio=YOUR_GPIO,keycode=YOUR_KEY_CODE,label="my_button"
dtoverlay=gpio-key,gpio=21,active_low=1,gpio_pull=up,keycode=116,label="POWER"
dtoverlay=gpio-key,gpio=20,active_low=1,gpio_pull=up,keycode=115,label="VOLUME_UP"
dtoverlay=gpio-key,gpio=26,active_low=1,gpio_pull=up,keycode=114,label="VOLUME_DOWN"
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
- Battery