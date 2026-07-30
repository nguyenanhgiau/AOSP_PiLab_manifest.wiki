---
title: Debugging
---
# Establish an ADB connection from the remote

In some cases, your device was not connected directly to your build machine. So, how could you establish the ADB connection between the workstation and your device for debugging?

This is a common situation in AOSP development; we need to connect the Android device to a local machine and use this computer as a bridge.

Workstation <-SSH-> Local <-USB cable-> Rpi4

1. Establish the SSH connection from Local to Workstation without requiring entering a password
2. On the workstation: adb kill-server
3. On the local: 
- [ ] ssh -R 5037:localhost:5037 user@workstation_ipaddress # ssh and reverse-forward port 5037
- [ ] adb devices # expect your device to be enumerated
- [ ] cd /aosp/path
- [ ] source build/envsetup.sh
- [ ] lunch your_target
- [ ] adb remount
- [ ] adb sync

