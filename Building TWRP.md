# Building TWRP

## Disclaimer

If you do not trust the Bitly links in any of the documents,
you can append `+` to the end of the URLs to preview them.

## Installing Build Dependencies

These are needed to compile any Android-related product.

|                   Ubuntu Version | Install Guide                                                                                    |
| -------------------------------: | :----------------------------------------------------------------------------------------------- |
|                     Ubuntu 18.04 | [Link](https://bit.ly/androidbuilddeps_ubuntu1804 "Installing required packages (Ubuntu 18.04)") |
|                     Ubuntu 14.04 | [Link](https://bit.ly/androidbuilddeps_ubuntu1404 "Installing required packages (Ubuntu 14.04)") |
| Ubuntu 12.04 _(not recommended)_ | [Link](https://bit.ly/androidbuilddeps_ubuntu1204 "Installing required packages (Ubuntu 12.04)") |

## Installing OpenJDK 7

**1.** Download OpenJDK 7 from Oracle.
[Link](https://bit.ly/oracleopenjdk7 "Oracle OpenJDK 7 - 18 December 2014 Build")

**2.** Extract the TAR archive into `~/.jdk_7`.
Do not copy the files out of `java-se-7u75-ri`.

## Installing Repo Tool

You can refer to [this guide](https://bit.ly/installingrepo_android "Installing Repo") for installing Repo.

## Syncing Sources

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

## Building

Run the following commands:

```bash
OLDPATH=$PATH
OLDJAVAHOME=$JAVA_HOME
export PATH="$HOME/.jdk_7/java-se-7u75-ri/bin:$PATH"
export JAVA_HOME="$HOME/.jdk_7/java-se-7u75-ri"
cd ~/TWRP
source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true
export LC_ALL=C
lunch omni_j1pop3g-eng
make -j$(nproc --all) recoveryimage
export PATH=$OLDPATH
export JAVA_HOME=$OLDJAVAHOME
```

After you are done, you can find your TWRP build in `~/TWRP/out/target/product/j1pop3g/recovery.img`.

**Happy building!**
