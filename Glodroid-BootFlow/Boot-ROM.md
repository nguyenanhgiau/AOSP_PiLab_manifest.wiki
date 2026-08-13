---
title: Boot ROM
---
# BOOT ROM stage on Rpi4:
1. Power-On Reset (POR) & VideoCore Activation:
- When power is initially applied to the board, the main ARM Cortex-A72 CPU cores are completely locked down in a physical reset state.
- Instead of the CPU, the power management routing wakes up the VideoCore VI GPU.
- A low-power management processor inside the GPU architecture handles the absolute initial execution thread.
2. On-Chip Boot ROM & SPI EEPROM Execution:

Unlike older Raspberry Pi models (like the RPi 3) that relied on a bootcode.bin file, the RPi4 handles early booting differently due to its complex silicon design.

- The GPU executes a tiny piece of hard-coded, unchangeable software burnt into the silicon chip: the on-chip Boot ROM.
- Because this raw Boot ROM does not contain a FAT32 file system driver, it cannot read files directly from an SD card or USB.
- Instead, the Boot ROM initializes the onboard master SPI bus and reads from a dedicated non-volatile hardware chip: the SPI EEPROM (SPI Flash).
- The Boot ROM copies the boot code from this EEPROM chip into the SoC's Internal L2 Cache/SRAM (used as temporary working memory) and jumps execution over to it.
3. Locating the Boot Medium & Loading start4.elf:

Once the EEPROM application is running inside the internal SRAM, it takes over the media parsing logic.
- It initializes memory protocols and scans for your primary boot medium, reading the FAT32 partition of your microSD card or USB drive.
- It locates and fetches start4.elf (the primary VideoCore GPU firmware) and loads it into the system cache.
- At this point, the GPU fully wakes up, configures hardware clocks, and takes complete control of the boot sequence.

4. Hardware Configuration & U-Boot Handoff

With start4.elf running on the GPU, the system prepares the environment for the next stage.
- Parsing Configurations: The GPU firmware reads the [config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html).
- Intercepting the Kernel: Because the GloDroid environment specifies kernel=u-boot.bin in the config.txt, the GPU halts the standard Linux kernel loading pipeline.
- Environment Setup: The GPU handles the initialization of the main LPDDR4 System RAM, loads the necessary Device Tree Blobs (.dtb), and maps required hardware overlays into the memory space.
- The Handoff: Finally, the GPU copies u-boot.bin to its execution address in RAM (commonly 0x00080000), releases the main ARM Cortex-A72 processor cores from their reset state, and instructs them to begin executing U-Boot.
