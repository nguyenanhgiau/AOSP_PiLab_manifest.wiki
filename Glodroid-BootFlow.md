---
title: Glodroid BootFlow
---
To discover the boot flow, we will make an image that will print all helpful information to show all stages of the boot process.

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