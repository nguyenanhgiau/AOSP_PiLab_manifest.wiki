---
title: OTA Upgrade
---
# Making an OTA package

```bash
source build/envsetup.sh
lunch rpi4-trunk_staging-userdebug
mkdir dist_output
make dist DIST_DIR=dist_output -j14
```

The output OTA package will reside at dist_output/rpi4-ota-***.zip

Now, we can put RPI4 into recovery/sideload mode and upgrade to the new OS version.

# [Sign builds for release](https://source.android.com/docs/core/ota/sign_builds)
## Generate the release keys
```bash
subject='/C=VN/ST=HoChiMinh/L=HoChiMinh/O=MyCompany, Inc./OU=Android Engineering/CN=Raspberry/emailAddress=nguyenanhgiau1008@gmail.com'
```
In that:
- C: country
- ST: state/province
- L: locality
- O: organization
- OU: organization unit
- CN: common name
- emailAddress: email address

```bash
mkdir ~/.android-certs
for x in releasekey platform shared media networkstack; do \
    ./development/tools/make_key ~/.android-certs/$x "$subject"; \
  done
```
## Sign OTA package


