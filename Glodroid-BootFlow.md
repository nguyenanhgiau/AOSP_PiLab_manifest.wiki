---
title: Glodroid BootFlow on RPI4
---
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
4. Init process: Parses init.rc scripts, mounts file systems, launches Zygote, launches system process.
5. Zygote: Sets up Java Runtime and init memory for Android objects.
6. System server: First Java component in the system, starts core Android services.

## BOOT ROM:
1. BootROM Execution: When power is applied, the on-chip BootROM executes. It scans the SPI EEPROM (or falls back to SD/USB if EEPROM isn't programmed for network/USB booting) to find the primary bootloader image.
2. VideoCore (VPU) Initialization: 
- [ ] The VideoCore GPU reads the first FAT32 partition of the storage media.
- [ ] It loads the VPU firmware (start4.elf) and configuration files ([config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html)). 
3. Loading U-Boot (kernel=u-boot.bin):
- [ ] During this stage, the GPU processes config.txt. By setting the directive kernel=u-boot.bin, you instruct the GPU to load the U-Boot binary into memory (RAM) instead of the standard Linux Kernel. 
- [ ] The GPU also loads device tree files (.dtb) and any required hardware overlays into the memory space. 
- [ ] The VPU configures system clocks, enables RAM, and releases the ARM Cortex-A72 CPU from reset, passing control to U-Boot.

## Bootloader
1. Low-Level ARM Initialization
- [ ] Cache & MMU setup: U-Boot sets up the early memory management unit (MMU) mappings and enables the instruction caches for the Cortex-A72 cores to speed up execution.
- [ ] Relocation: U-Boot executes its standard "relocation" process, where it calculates the upper limits of your available LPDDR4 RAM and copies its own execution code to the top of the memory space, freeing up the lower memory segments for the upcoming Android Kernel.
2. Reading the Bootloader Control Block (BCB)
- [ ] U-Boot reads the BCB (Bootloader Control Block) metadata, which is typically stored in a dedicated raw block partition (often inside the misc partition).
- [ ] The Check: It parses commands populated into the BCB by the Android framework during a previous run (e.g., if a user selected "Reboot to recovery" or "Factory Reset" inside Android).
3. Conditional Branching Logic in GloDroid
U-Boot evaluates the state data from the BCB and internal hardware registers to decide how to format the environment variables before hitting the kernel execution target.

3.1. Scenario A: Hardware / Fastboot Mode Triggered
- [ ] If a physical target button/shortcut is active or if the BCB contains a direct flash command (e.g., bootonce-fastboot), U-Boot halts the automated boot counter.
- [ ] It drops into its native Fastboot Protocol Engine loop over the Raspberry Pi 4's USB OTG port. Control stays locked inside U-Boot awaiting partitioning or flashing commands from a host PC; the Linux kernel is never loaded.

3.2. Scenario B: Normal OS Boot vs. Recovery Routing

If no fastboot loop is requested, U-Boot prepares to load the single, unified Android boot.img containing the kernel and the master ramdisk. It determines the mode of operation solely through properties injected into the Kernel Command Line (bootargs):
- [ ] For Normal Boot: U-Boot appends androidboot.force_normal_boot=1 to the command line parameters. This explicitly tells the incoming First-Stage init process to ignore recovery structures in the ramdisk and jump straight to the standard system container assembly.
- [ ] For Recovery Boot: If the BCB specified a recovery request (like boot-recovery), U-Boot omits the normal boot flag or modifies the line to append recovery parameters.

4. Preparing FDT (Flattened Device Tree) & Loading the Unified Boot Image
- [ ] Image Loading: U-Boot reads the standard Android compiled boot image structure (boot.img or vendor_boot.img) from storage into system memory.
- [ ] FDT Injection: It combines the baseline hardware Device Tree Blobs (.dtb) prepared by the VPU with additional system overlays. Crucially, U-Boot modifies the chosen node /chosen/bootargs inside the device tree structure to inject the final compiled string containing the AOSP hardware parameters, partition locations, and your mode selection flags (e.g., console=ttyS0,115200 androidboot.force_normal_boot=1...).

5. Hand-off
- [ ] U-Boot executes the [bootcommand](https://gitlab.com/glodroid_platform/glodroid/glodroid-configuration/-/blob/glodroid-a17/platform/common/broadcom/uboot.config?ref_type=heads#L1).
- [ ] It cleans up caches, disables its own interrupts, sets the CPU registers ($X0$ pointing to the memory location of the FDT), and jumps execution straight to the entrance vector of the 64-bit Linux Kernel. U-Boot is purged from RAM, and control is lost.

## Kernel

## Init

## Zygote

## System Server

# [Optimize boot times](https://source.android.com/docs/core/perf/boot-times)


