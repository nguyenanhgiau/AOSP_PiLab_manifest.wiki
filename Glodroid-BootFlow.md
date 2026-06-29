---
title: Glodroid BootFlow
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
- [ ] It loads the VPU firmware (start4.elf) and configuration files (config.txt). 
3. Loading U-Boot (kernel=u-boot.bin):
- [ ] During this stage, the GPU processes config.txt. By setting the directive kernel=u-boot.bin, you instruct the GPU to load the U-Boot binary into memory (RAM) instead of the standard Linux Kernel. 
- [ ] The GPU also loads device tree files (.dtb) and any required hardware overlays into the memory space. 
- [ ] The VPU configures system clocks, enables RAM, and releases the ARM Cortex-A72 CPU from reset, passing control to U-Boot.

## Bootloader


# [Optimize boot times](https://source.android.com/docs/core/perf/boot-times)


