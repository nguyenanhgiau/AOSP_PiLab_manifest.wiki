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
4. Init process: Parses init.rc scripts, mounts file systems, launches Zygote.
5. Zygote: Sets up Java Runtime, init memory for Android objects and launches system process.
6. System server: First Java component in the system, starts core Android services.

# [Optimize boot times](https://source.android.com/docs/core/perf/boot-times)


