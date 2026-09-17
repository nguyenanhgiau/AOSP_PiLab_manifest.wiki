# Glodroid BootFlow on RPI4
To discover the boot flow, we will make an image that will print all helpful information to show all stages of the boot process.

# Preparation

Enable bootloader log
```bash
enable_uart=1
uart_2ndstage=1
```

Enable kernel output
```txt
printk.devkmsg=on
```

increase system log level
```mk
PRODUCT_SYSTEM_PROPERTIES += sys.init_log_level=8
```

# [The standard boot process](https://source.android.com/docs/automotive/power/boot_time)
1. Boot ROM: Loads the first stage of the boot loader into internal RAM.
2. Bootloader: Inits memories, verifies for security, and loads kernel.
3. Kernel: Sets up interrupt controllers, memory protection, caches, and scheduling; launches user space processes.
4. Init process: Parses init.rc scripts, mounts file systems, launches Zygote.
5. Zygote: Sets up Java Runtime, init memory for Android objects and launches system process.
6. System server: First Java component in the system, starts core Android services.

# [Optimize boot times](https://source.android.com/docs/core/perf/boot-times)

# BOOT ROM stage on Rpi4:
## 1. Power-On Reset (POR) & VideoCore Activation:
- When power is initially applied to the board, the main ARM Cortex-A72 CPU cores are completely locked down in a physical reset state.
- Instead of the CPU, the power management routing wakes up the VideoCore VI GPU.
- A low-power management processor inside the GPU architecture handles the absolute initial execution thread.
## 2. On-Chip Boot ROM & SPI EEPROM Execution:

Unlike older Raspberry Pi models (like the RPi 3) that relied on a bootcode.bin file, the RPi4 handles early booting differently due to its complex silicon design.

- The GPU executes a tiny piece of hard-coded, unchangeable software burnt into the silicon chip: the on-chip Boot ROM.
- Because this raw Boot ROM does not contain a FAT32 file system driver, it cannot read files directly from an SD card or USB.
- Instead, the Boot ROM initializes the onboard master SPI bus and reads from a dedicated non-volatile hardware chip: the SPI EEPROM (SPI Flash).
- The Boot ROM copies the boot code from this EEPROM chip into the SoC's Internal L2 Cache/SRAM (used as temporary working memory) and jumps execution over to it.
## 3. Locating the Boot Medium & Loading start4.elf:

Once the EEPROM application is running inside the internal SRAM, it takes over the media parsing logic.
- It initializes memory protocols and scans for your primary boot medium, reading the FAT32 partition of your microSD card or USB drive.
- It locates and fetches start4.elf (the primary VideoCore GPU firmware) and loads it into the system cache.
```txt
5.51 Starting start4x.elf @ 0xfec00200 partition 1
```
- At this point, the GPU fully wakes up, configures hardware clocks, and takes complete control of the boot sequence.

## 4. Hardware Configuration & U-Boot Handoff

With start4.elf running on the GPU, the system prepares the environment for the next stage.
- Parsing Configurations: The GPU firmware reads the [config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html).
```txt
MESS:00:00:06.284486:0: brfs: File read: /mfs/sd/config.txt
```
- Environment Setup: The GPU handles the initialization of the main LPDDR4 System RAM, loads the necessary Device Tree Blobs (.dtb), 
```log
MESS:00:00:07.330631:0: dtb_file 'bcm2711-rpi-4-b.dtb'
MESS:00:00:07.347473:0: brfs: File read: /mfs/sd/bcm2711-rpi-4-b.dtb
MESS:00:00:07.350771:0: Loaded 'bcm2711-rpi-4-b.dtb' to 0x100 size 0xdc31
````
and maps required hardware overlays into the memory space.
```log
MESS:00:00:07.514606:0: brfs: File read: /mfs/sd/overlays/ov5647.dtbo
MESS:00:00:07.625596:0: Loaded overlay 'ov5647'
...
MESS:00:00:07.919995:0: brfs: File read: /mfs/sd/overlays/dwc2.dtbo
MESS:00:00:07.938839:0: Loaded overlay 'dwc2'
...
MESS:00:00:08.003074:0: brfs: File read: /mfs/sd/overlays/vc4-kms-v3d-pi4.dtbo
MESS:00:00:08.167034:0: Loaded overlay 'vc4-kms-v3d-pi4'
...
MESS:00:00:08.568733:0: brfs: File read: /mfs/sd/overlays/cma.dtbo
MESS:00:00:08.582510:0: Loaded overlay 'cma'
...
```
- Establishing the Secure World (EL3): bl31.bin quickly initializes the secure environment as configured in config.txt, 
```txt
armstub=bl31.bin
```
You can find the source code of bl31.bin at: glodroid/bootloader/atf
It sets up the PSCI power handlers, and then purposely drops its own privilege level down to EL2. Without bl31.bin providing the PSCI services, the Android Linux kernel would only boot on CPU0 and would have no standardized way to wake up CPU1, CPU2, and CPU3.
```log
MESS:00:00:09.496826:0: brfs: File read: /mfs/sd/bl31.bin
MESS:00:00:09.499112:0: Loaded 'bl31.bin' to 0x0 size 0xd073
...
MESS:00:00:09.611180:0:NOTICE:  BL31: v2.5(debug):a127b99d5
NOTICE:  BL31: Built : 17:41:26, Jun 20 2026
INFO:    Changed device tree to advertise PSCI.
INFO:    ARM GICv2 driver initialized
INFO:    BL31: Initializing runtime services
INFO:    BL31: cortex_a72: CPU workaround for 859971 was applied
WARNING: BL31: cortex_a72: CPU workaround for 1319367 was missing!
INFO:    BL31: cortex_a72: CPU workaround for cve_2017_5715 was applied
INFO:    BL31: cortex_a72: CPU workaround for cve_2018_3639 was applied
INFO:    BL31: Preparing for EL3 exit to normal world
```
- Intercepting the Kernel: Because the GloDroid environment specifies kernel=u-boot.bin in the config.txt, the GPU halts the standard Linux kernel loading pipeline.
```txt
kernel=u-boot.bin
```
- The Handoff: Finally, the GPU copies u-boot.bin to its execution address in RAM (commonly 0x00080000), releases the main ARM Cortex-A72 processor cores from their reset state, and instructs them to begin executing U-Boot.
```log
MESS:00:00:09.580689:0: brfs: File read: /mfs/sd/u-boot.bin
MESS:00:00:09.583162:0: Loaded 'u-boot.bin' to 0x200000 size 0xbf4c8
...
U-Boot 2025.01-rc3-g4ed81370aab9 (Aug 10 2026 - 14:26:36 +0700)
```

# Bootloader Flow
```mermaid
flowchart TD
    Bootloader.1[Low-level ARM initialization] --> Bootloader.2.1(Define GPT and boot arguments)
    Bootloader.2.1 --> Bootloader.2.2(Rename and expand userdata partition)
    Bootloader.2.2 --> Bootloader.2.3{Check buttons?}
    Bootloader.2.3 --> Bootloader.2.4{Read Bootloader Control Block?}
    Bootloader.2.4 --> Bootloader.2.5[start kernel]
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
When creating the image for the SD Card, the flash tool just reserves a small partition named userdata_placeholder because it doesn't know the real size of the SD Card. Therefore, at the first boot, this script will rename this partition to userdata, then expand to the full empty size of the memory.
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
- Not pressed -> Normal boot - jump to the next stage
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
U-Boot reads the BCB (Bootloader Control Block) metadata, which is typically stored in a dedicated raw block partition (the misc partition). It parses commands populated into the BCB by the Android framework during a previous run (e.g., if a user selected "Reboot to recovery" or "Factory Reset" inside Android). The behaviours are like the buttons checking:
- command==bootonce-bootloader: enter fastboot mode
- command==boot-fastboot: setenv androidrecovery true
- command==boot-recovery: setenv androidrecovery true
- command is empty: normal boot - go to the next stage

### 2.5. Bootcmd_start
- If the bootscript checks the environment variable androidrecovery was NOT set (the normal boot), it will add a flag "androidboot.force_normal_boot=1" to the kernel command line. So that the init will boot normally; Otherwise, the flag "androidboot.force_normal_boot=1" will be skipped, and the init will start the recovery mode.
- It specifies the RAM address where the boot image and fdt are located.
- Start kernel

# Bootloader code
- Source: [glodroid/bootloader/u-boot](https://gitlab.com/glodroid_platform/glodroid/bootloader/u-boot.git)
- The U-boot makefile that hooks to rpi4 build: glodroid/configuration/platform/uboot/uboot.mk
- U-Boot configuration in device/brcm/rpi4/device.mk:
- [ ] UBOOT_DEFCONFIG := rpi_4_defconfig # define in device/brcm/rpi4/device.mk
- [ ] platform/common/uboot.config # common
- [ ] platform/common/broadcom/uboot.config # specific for rpi
- Intermediate files: $(PRODUCT_OUT)/obj/UBOOT_OBJ
- Output: bootloader-sd.img
