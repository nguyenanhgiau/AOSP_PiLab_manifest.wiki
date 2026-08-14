---
title: Bootloader
---
# Bootloader Flow
## 1. Low-Level ARM Initialization
- Cache & MMU setup: U-Boot sets up the early memory management unit (MMU) mappings and enables the instruction caches for the Cortex-A72 cores to speed up execution.
- Relocation: U-Boot executes its standard "relocation" process, where it calculates the upper limits of your available LPDDR4 RAM and copies its own execution code to the top of the memory space, freeing up the lower memory segments for the upcoming Android Kernel.
## 2. Executing the GloDroid's bootscript:
Instead of hardcoding the boot logic directly into U-Boot's core executable, GloDroid utilizes a dedicated script (sourced from [bootscript.cpp](https://gitlab.com/glodroid_platform/device/glodroid/-/blob/glodroid-a17/platform/uboot/bootscript.cpp?ref_type=heads) and compiled into a boot.scr image) to act as the master traffic controller. This script provides a code-level blueprint for how U-Boot constructs environment variables and overrides the device tree on your Raspberry Pi 4.
- Location: [device/brcm/rpi4/platform/uboot/bootscript.cpp](https://gitlab.com/glodroid_platform/device/glodroid/-/blob/glodroid-a17/platform/uboot/bootscript.cpp?ref_type=heads)
- Makefile: [device/brcm/rpi4/platform/uboot/uboot.mk](https://gitlab.com/glodroid_platform/device/glodroid/-/blob/glodroid-a17/platform/uboot/uboot.mk?ref_type=heads#L144)
- Output: out/target/product/rpi4/gen/BOOTSCRIPT/boot.txt
### Check The Physical Buttons (The First Check)
```txt
#define DEVICE_HANDLE_BUTTONS() \
    gpio input 16; \
    gpio read volume_down 16; \
    if test STRESC(${volume_down}) = STRESC(1); \
    then \
        echo "volume down pressed"; \
        run enter_fastboot; \
    fi; \
    gpio input 20; \
    gpio read volume_up 20; \
    if test STRESC(${volume_up}) = STRESC(1); \
    then \
        echo "volume up pressed"; \
        setenv androidrecovery true; \
    fi;
```

### Reading the Bootloader Control Block (BCB)
```txt
 bcb ab_select slot_name mmc \${mmc_bootdev}#misc --no-dec || run enter_fastboot ;

 bcb load $mmc_bootdev misc ;
 /* Handle $ adb reboot bootloader */
 bcb test command = bootonce-bootloader && bcb clear command && bcb store && run enter_fastboot ;
 /* Handle $ adb reboot fastboot */
 bcb test command = boot-fastboot && setenv androidrecovery true ;
 /* Handle $ adb reboot recovery (Android 11+) */
 bcb test command = boot-recovery && setenv androidrecovery true ;
```
- U-Boot reads the BCB (Bootloader Control Block) metadata, which is typically stored in a dedicated raw block partition (often inside the misc partition).
- The Check: It parses commands populated into the BCB by the Android framework during a previous run (e.g., if a user selected "Reboot to recovery" or "Factory Reset" inside Android).
## 3. Conditional Branching Logic in GloDroid
U-Boot evaluates the state data from the BCB and internal hardware registers to decide how to format the environment variables before hitting the kernel execution target.

### 3.1. Scenario A: Hardware / Fastboot Mode Triggered
- If a physical target button/shortcut is active or if the BCB contains a direct flash command (e.g., bootonce-fastboot), U-Boot halts the automated boot counter.
- It drops into its native Fastboot Protocol Engine loop over the Raspberry Pi 4's USB OTG port. Control stays locked inside U-Boot awaiting partitioning or flashing commands from a host PC; the Linux kernel is never loaded.

### 3.2. Scenario B: Normal OS Boot vs. Recovery Routing

If no fastboot loop is requested, U-Boot prepares to load the single, unified Android boot.img containing the kernel and the master ramdisk. It determines the mode of operation solely through properties injected into the Kernel Command Line (bootargs):
- For Normal Boot: U-Boot appends androidboot.force_normal_boot=1 to the command line parameters. This explicitly tells the incoming First-Stage init process to ignore recovery structures in the ramdisk and jump straight to the standard system container assembly.
- For Recovery Boot: If the BCB specified a recovery request (like boot-recovery), U-Boot omits the normal boot flag or modifies the line to append recovery parameters.

## 4. Preparing FDT (Flattened Device Tree) & Loading the Unified Boot Image
- Image Loading: U-Boot reads the standard Android compiled boot image structure (boot.img or vendor_boot.img) from storage into system memory.
- FDT Injection: It combines the baseline hardware Device Tree Blobs (.dtb) prepared by the VPU with additional system overlays. Crucially, U-Boot modifies the chosen node /chosen/bootargs inside the device tree structure to inject the final compiled string containing the AOSP hardware parameters, partition locations, and your mode selection flags (e.g., console=ttyS0,115200 androidboot.force_normal_boot=1...).

## 5. Hand-off
- U-Boot executes the [bootcommand](https://gitlab.com/glodroid_platform/glodroid/glodroid-configuration/-/blob/glodroid-a17/platform/common/broadcom/uboot.config?ref_type=heads#L1).
- It cleans up caches, disables its own interrupts, sets the CPU registers ($X0$ pointing to the memory location of the FDT), and jumps execution straight to the entrance vector of the 64-bit Linux Kernel. U-Boot is purged from RAM, and control is lost.

# Bootloader code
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