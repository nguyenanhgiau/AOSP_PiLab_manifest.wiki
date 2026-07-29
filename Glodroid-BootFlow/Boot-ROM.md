---
title: Boot ROM
---
# BOOT ROM flow on Rpi4:
1. BootROM Execution: When power is applied, the on-chip BootROM executes. It scans the SPI EEPROM (or falls back to SD/USB if EEPROM isn't programmed for network/USB booting) to find the primary bootloader image.
2. VideoCore (VPU) Initialization: 
- [ ] The VideoCore GPU reads the first FAT32 partition of the storage media.
- [ ] It loads the VPU firmware (start4.elf) and configuration files ([config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html)). 
3. Loading U-Boot (kernel=u-boot.bin):
- [ ] During this stage, the GPU processes config.txt. By setting the directive kernel=u-boot.bin, you instruct the GPU to load the U-Boot binary into memory (RAM) instead of the standard Linux Kernel. 
- [ ] The GPU also loads device tree files (.dtb) and any required hardware overlays into the memory space. 
- [ ] The VPU configures system clocks, enables RAM, and releases the ARM Cortex-A72 CPU from reset, passing control to U-Boot.

# Boot ROM code
