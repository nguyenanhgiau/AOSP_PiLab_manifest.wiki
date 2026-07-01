---
title: OTA Upgrade
---
Making an OTA package

```bash
source build/envsetup.sh
lunch rpi4-trunk_staging-userdebug
mkdir dist_output
make dist DIST_DIR=dist_output -j14
```

The output OTA package will reside at dist_output/rpi4-ota-***.zip

Now, we can put RPI4 into recovery/sideload mode and upgrade to the new OS version.