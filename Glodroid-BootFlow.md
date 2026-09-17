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

