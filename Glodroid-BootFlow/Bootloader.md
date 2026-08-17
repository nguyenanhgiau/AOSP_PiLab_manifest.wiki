---
title: Bootloader
---
# Bootloader Flow
```mermaid
flowchart TD
    Bootloader.0[BL31] --> Bootloader.1[Low-level ARM initialization]
    Bootloader.1[Low-level ARM initialization] --> Bootloader.2.1(Define GPT and boot arguments)
    Bootloader.2.1 --> Bootloader.2.2(Rename and expand userdata partition)
    Bootloader.2.2 --> Bootloader.2.3{Check buttons?}
    Bootloader.2.3 --> Bootloader.2.4{Read Bootloader Control Block?}
    Bootloader.2.4 --> Bootloader.2.5[start kernel]

    click Bootloader.1 "https://gitlab.com/glodroid_platform/glodroid_manifest/-/wikis/Glodroid-BootFlow/Bootloader?edit=true#1-low-level-arm-initialization" "Open Low-Level ARM Initialization"
```
## 1. Low-Level ARM Initialization
- Cache & MMU setup: U-Boot sets up the early memory management unit (MMU) mappings and enables the instruction caches for the Cortex-A72 cores to speed up execution.
- Relocation: U-Boot executes its standard "relocation" process, where it calculates the upper limits of your available LPDDR4 RAM and copies its own execution code to the top of the memory space, freeing up the lower memory segments for the upcoming Android Kernel.
## 2. Executing the GloDroid's bootscript:
Instead of hardcoding the boot logic directly into U-Boot's core executable, GloDroid utilizes a dedicated script (sourced from [bootscript.cpp](https://gitlab.com/glodroid_platform/device/glodroid/-/blob/glodroid-a17/platform/uboot/bootscript.cpp?ref_type=heads) and compiled into a boot.scr image) to act as the master traffic controller. This script provides a code-level blueprint for how U-Boot constructs environment variables and overrides the device tree on your Raspberry Pi 4.
- Location: [device/brcm/rpi4/platform/uboot/bootscript.cpp](https://gitlab.com/glodroid_platform/device/glodroid/-/blob/glodroid-a17/platform/uboot/bootscript.cpp?ref_type=heads)
- Makefile: [device/brcm/rpi4/platform/uboot/uboot.mk](https://gitlab.com/glodroid_platform/device/glodroid/-/blob/glodroid-a17/platform/uboot/uboot.mk?ref_type=heads#L144)
- Raw Output: out/target/product/rpi4/gen/BOOTSCRIPT/boot.txt

### 2.1. Define the partition table (GPT) and initialize the boot arguments
```txt
setenv partitions "uuid_disk=\${uuid_gpt_disk}"
setenv partitions "${partitions}"";name=bootloader,start=128K,size=130944K,uuid=\${uuid_gpt_bootloader}"
setenv partitions "${partitions}"";name=uboot-env,size=512K,uuid=\${uuid_gpt_reserved}"
setenv partitions "${partitions}"";name=misc,size=512K,uuid=\${uuid_gpt_misc}"
...
setenv bootargs " init=/init rootwait ro androidboot.boottime=223.708 androidboot.selinux=enforce"
setenv bootargs "${bootargs}"" androidboot.revision=1.0 androidboot.board_id=0x1234567 androidboot.serialno=${serial#}"
setenv bootargs "${bootargs}"" firmware_class.path=/vendor/etc/firmware"
setenv bootargs "${bootargs}"" ${debug_bootargs} printk.devkmsg=on androidboot.workaround=is_here"
```

### 2.2. Rename and resize the userdata partition
When creating the image for the SD Card, the flash tool just reserves a small partition named userdata_placehold because it doesn't know the real size of the SD Card. Therefore, at the first boot, this script will rename this partition to userdata, then expand to the full empty size of the memory.
```txt
    echo "Renaming userdata_placeholder partition to userdata...";
    gpt read mmc ${mmc_bootdev} current_layout
    setexpr new_layout gsub "name=userdata_placeholder" "name=userdata" ${current_layout}
    gpt write mmc ${mmc_bootdev} ${new_layout}
    echo "The userdata_placeholder partition has been renamed to userdata.";
    echo "Expanding userdata partition to fill the entire drive...";
    gpt read mmc ${mmc_bootdev} expanded_layout
    setexpr final_layout gsub "name=userdata,start=[^,]*,size=[^,]*,uuid" "name=userdata,start=[^,]*,size=-,uuid" ${expanded_layout}
    gpt write mmc ${mmc_bootdev} ${final_layout}
    echo "The userdata partition has been expanded.";
```

### 2.3. Check The Physical Buttons
This script configured gpio_16 as the VOLUME_DOWN button and gpio_20 as the VOLUME_UP button. At boot time, it checks if these buttons were pressed to enter the correct modes:
- VOLUME_DOWN is pressed -> enter the fastboot mode: It drops into its native Fastboot Protocol Engine loop over the Raspberry Pi 4's USB OTG port. Control remains locked in U-Boot, awaiting partitioning or flashing commands from a host PC; the Linux kernel is never loaded.
- VOLUME_UP is pressed -> set androidrecovery=true
- Not pressed -> jump to the next stage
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

### 2.4. Check the Bootloader Control Block (BCB)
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
U-Boot reads the BCB (Bootloader Control Block) metadata, which is typically stored in a dedicated raw block partition (the misc partition). It parses commands populated into the BCB by the Android framework during a previous run (e.g., if a user selected "Reboot to recovery" or "Factory Reset" inside Android). Like the buttons checking:
- command==bootonce-bootloader: enter fastboot mode
- command==boot-fastboot: setenv androidrecovery true
- command==boot-recovery: setenv androidrecovery true

### 2.5. Bootcmd_start
- If the bootscript checks the environment variable androidrecovery was NOT set (the normal boot), it will add a flag "androidboot.force_normal_boot=1" to the kernel command line. So that the init will boot normally. Otherwise, the flag "androidboot.force_normal_boot=1" will be skipped, and the init will start the recovery mode.
- It specifies the RAM address where the boot image and fdt are located.
- Start kernel

# Bootloader code

The entry point of U-boot: glodroid/configuration/platform/uboot/uboot.mk

Source: [glodroid/bootloader/u-boot](https://gitlab.com/glodroid_platform/glodroid/bootloader/u-boot.git)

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