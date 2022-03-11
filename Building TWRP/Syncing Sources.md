# Syncing Sources

This is for the Android 5.1 branch of TWRP.

**1.** Create the folder `~/TWRP` and enter the directory using the command `cd ~/TWRP`.

**2.** Run the following commands to sync the minimal TWRP sources:

```bash
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-5.1
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all)
```

**3.** Run the following command to sync the device tree:

```bash
git clone --branch twrp-5.1 --single-branch https://github.com/J110H-Android/android_device_samsung_j1pop3g.git ~/TWRP/device/samsung/j1pop3g
```
