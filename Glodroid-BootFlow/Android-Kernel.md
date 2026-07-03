---
title: 2. Android Kernel
---
This page describes the Android kernel of Glodroid.

In device/brcm/rpi4/device.mk
```mk
KERNEL_SRC       := glodroid/kernel/broadcom
KERNEL_DEFCONFIG := $(KERNEL_SRC)/arch/arm64/configs/android_rpi4_defconfig

KERNEL_FRAGMENTS := \
    $(LOCAL_PATH)/kernel.config \

KERNEL_DTB_FILE := broadcom/bcm2711-rpi-4-b.dtb
```

The entry makefile: glodroid/configuration/platform/kernel/kernel.mk

Kernel config: 
- device/brcm/rpi4/kernel.config

Kernel intermediate folder: $OUT/obj/GLODROID/KERNEL/
Kernel image: in boot.img