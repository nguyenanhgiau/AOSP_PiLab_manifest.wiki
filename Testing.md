---
title: Testing
---
# [Skip confirmation for testing](https://source.android.com/docs/setup/create/new-device#ANDROID_VENDOR_KEYS)

The ADB_VENDOR_KEYS environment variable enables device manufacturers to access debuggable builds (-userdebug and -eng, but not -user) over adb without manual authorization. Normally adb generates a unique RSA authentication key for each client computer, which it will send to any connected device. This is the RSA key shown in the adb authorization dialog. As an alternative you can build known keys into the system image and share them with the adb client. This is useful for OS development and especially for testing because it avoids the need to manually interact with the adb authorization dialog.
1. Generate a key pair using:
```bash
mkdir adb_key
cd adb_key/
adb keygen adb_rpi4 # generate an adb vendor private key, DON'T SHARE THIS KEY
adb pubkey adb_rpi4 > adb_rpi4.pub # extract the public key
```
2. Place the public key somewhere in the source tree.
3. Set the build variable PRODUCT_ADB_KEYS to point to your public key. Google does this by adding an Android.mk file in the key directory that says PRODUCT_ADB_KEYS := $(LOCAL_PATH)/$(PLATFORM_VERSION).adb_key.pub, which helps ensure that we remember to generate a new key pair for each OS version. Or export it before running the make command:
```bash
source build/envsetup.sh
export PRODUCT_ADB_KEYS=/path/to/the_public_key
lunch target
_get_build_var_cached PRODUCT_ADB_KEYS # check the variable
make images -j$(nproc)
```
4. On the test machine, to use these vendor keys, an engineer only needs to set the ADB_VENDOR_KEYS environment variable to point to the directory in which the key pairs are stored. This tells adb to try these canonical keys first, before falling back to the generated host key that requires manual authorization. When adb can't connect to an unauthorized device, the error message will suggest that you set ADB_VENDOR_KEYS if it's not already set.
```bash
export ADB_VENDOR_KEYS=/path/to/the_private_key
adb kill-server
adb devices
```

# Smoke Test
1. Able to boot normally
2. Able to flash via fastboot
3. Able to be connected via adb
4. Able to enter recovery mode
5. Able to enter fastbootd
6. Functional:
- [ ] Graphic & Touchscreen
- [ ] Wifi
- [ ] Bluetooth
- [ ] Buttons
- [ ] Camera
- [ ] Audio
- [ ] OTA upgrade
- [ ] Factory Reset
