---
title: Bootloader
---
Glodroid uses U-boot as its bootloader with some customization.

The entry point of U-boot: glodroid/configuration/platform/uboot/uboot.mk

path: glodroid/bootloader/u-boot
remote: [gitlab.com/glodroid_platform/glodroid/bootloader/u-boot](https://gitlab.com/glodroid_platform/glodroid/bootloader/u-boot.git)

RPI also uses [config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html) for the early bootloader, which was found at:
device/brcm/rpi4/boot/config.txt

TODO: explain config.txt

The RPI's U-Boot configuration file is a combination of
- The standard U-Boot configuration: rpi_4_defconfig, which was defined at rpi4.mk#Line25
- The customization: 
1. GD common: glodroid/configuration/platform/common/uboot.config
2. GD's broadcom: glodroid/configuration/platform/common/broadcom/uboot.config
- U-boot script: glodroid/configuration/platform/uboot/bootscript.cpp

The output: out/target/product/rpi4/obj/UBOOT_OBJ/