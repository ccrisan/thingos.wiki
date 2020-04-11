* [How It Works](#how-it-works)
* [The `fwupdate` Command](#the-fwupdate-command)
* [Versions](#versions)
* [Version Listing Scripts](#version-listing-scripts)
* [Pre-upgrade Scripts](#pre-upgrade-scripts)
* [Post-upgrade Scripts](#post-upgrade-scripts)
* [Partition Sizes](#partition-sizes)
* [Rebuilding Initramfs Images](#rebuilding-initramfs-images)

---


## How It Works

The firmware update process is divided into five successive steps:

#### Downloading The New OS Image Archive

The very first thing the update process does is to make sure there's enough space on the SD card. The process will stop immediately unless there are at least 500MB available on the data partition
    
The `OS_FIRMWARE_*` settings from [`os.conf`](https://github.com/ccrisan/thingos/wiki/os.conf#os_firmware_method) are used to determine the version listing script that tells us where the OS images live (see [Version Listing Scripts](#version-listing-scripts below)). 

The board type from `/etc/board` and the given version string are used to determine which of the available listed versions will be used and from which URL the archive will be downloaded.
    
The archive file is downloaded in the `/data/.fwupdate` folder, using `curl`.

#### Extracting The OS Image Archive

The OS image archive needs to be extracted before it can be used. It contains the entire disk image that's going to be written to the SD card, compressed using gzip or xz. During this step, the file is decompressed.

The [pre-upgrade scripts](#pre-upgrade-scripts) are run at the end of this steps.

#### Flashing Boot Partition

First off we make a backup of the root partition in `/data/.fwupdate/old_boot`. We need this backup for preserving some settings that live on the boot partition and need to be kept across upgrades.

Then we make sure the system isn't rebooted during update (at least not internally), by temporarily renaming the `/sbin/reboot` file to `/sbin/reboot.bak`. Scripts and watchdogs that use this command to reboot the system won't be able to do it.

The full OS image contains two partitions: the *boot* partition and the *root* partition. During this step, only the boot partition is written. But before that, we ensure that the [allocated size](#partition-sizes) for the partition is enough, reallocating it if necessary and possible.

The boot partition is then unmounted and flashed using `dd`. `fdisk` is used to determine the partition offset inside the disk image.

The last part of this step is restoring boot configuration. After the boot partition is remounted, if the file `/usr/libexec/fw-restore-boot-cfg` is present, it is executed with the boot backup directory as argument. The script is responsible for effectively restoring files and/or contents inside files from the old boot directory to the new one. This file is board-specific and may be missing for some boards.
    
#### Preparing For Initramfs

We now ensure that the [allocated size](#partition-sizes) for the root partition is enough, reallocating it if necessary and possible.

The boot partition is remounted read-write so that boot configuration can be tweaked. The board-specific shell script `/usr/libexec/fw-prepare-boot` is executed then and it is expected to prepare the boot configuration so that it after reboot, the firmware update initramfs will be used.

The system is then rebooted.

#### Flashing Root Partition

The board-specific initramfs image file that is present on the boot partition is now used to assure an in-memory root filesystem so that the actual root partition can be safely overwritten.
    
The special [`init`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay-initramfs/init) script on the initramfs partition is executed. It starts by mounting the required pseudo-filesystems, the *boot* and the *data* partitions.
    
If the optional, board-specific file `/prepare_initramfs` is present on the initramfs image, it is executed to help preparing the board ramfs environment.
    
Then the root partition is read from the extracted disk image and written on the data partition, using the `dd` command.
    
Finally, the board-specific `/remove_initramfs` shell script is executed to commute the boot configuration back to normal (that is, straight to the OS, using the disk root filesystem).
    
The system is then rebooted.


## The `fwupdate` Command

The firmware update process is controlled via one single shell script called [`fwupdate`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/sbin/fwupdate). It can be invoked separately for each upgrade phase or it can be executed once and be instructed to perform a full "unattended" upgrade. The separate phases way is meant to be used by frontends so that some kind of progress can be displayed. The full upgrade command is usually helpful when upgrading manually, from the command line.

Here's a brief explanation of the `fwupdate` script usage:

 * `fwupdate versions [-j]` will simply list all available versions that match the currently running system; if `-j` is supplied, output is formatted as JSON and will contain all available details
 * `fwupdate current` will display the current version
 * `fwupdate download <version|url|file>` will download the OS image with the given version, from the given URL or local file
 * `fwupdate extract` will extract the previously downloaded OS image
 * `fwupdate flashboot` will flash the boot partition using the previously extracted OS image
 * `fwupdate flashreboot` will switch the boot configuration to flashing mode and will reboot
 * `fwupdate status` can be used at any moment to display the current firmware updating status, which is one of:
     * `idle`
     * `downloading`
     * `downloaded [version]`
     * `extracting [version]`
     * `extracted [version]`
     * `flashing boot [version]`
     * `boot flashed [version]`
     * `rebooting [version]`
     * `error: message`
 * `fwupdate upgrade <version|url|file>` will perform a full upgrade to the given version, URL or local file

If the phase order is not respected (e.g. `extract` is called before `download`), the `fwupdate` script will complain about missing required files. Calling the script for the same phase twice will simply repeat the phase (e.g. redownload the OS image).


## Versions

The version text should respect the [semver](https://semver.org/) specifications.

The file `/etc/version` contains the version of the currently running firmware. The file is also copied to `/data/etc/version` so that the OS can detect version mismatches between the system (root partition) and the data partition.


## Version Listing Scripts

The shell script [`list-versions-github`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/usr/libexec/list-versions-github), for example, will give details about all available versions for all supported boards. There's a corresponding variant for BitBucket, [`list-versions-bitbucket`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/usr/libexec/list-versions-bitbucket).

Other methods of listing firmware versions can be added by writing a corresponding helper script, naming it `list-versions-<method>` and placing it in `/usr/libexec/`. The new `method` should then be configured in `os.conf` in the variable [`OS_FIRMWARE_METHOD`](https://github.com/ccrisan/thingos/wiki/os.conf#os_firmware_method).

The script will be called with the value from [`OS_FIRMWARE_REPO`](https://github.com/ccrisan/thingos/wiki/os.conf#os_firmware_repo) as argument. It is then expected to write each known version at the standard output, line by line, in the following format:

    <version>|<prerelease>|<board>|<url>|<date>|<published>

The returned fields have the following meaning:

 * `version` is the version string of the OS image (e.g. `3.14.15-beta.2`)
 * `prerelease` is either `true` or `false`, helping the system distinguish between *stable* releases and *prereleases*
 * `board` is the name of the board, helping the system select OS images that match the current board, based on `/etc/board`
 * `url` is the actual URL where the OS image archive can be downloaded from
 * `date` is the release date in the format `YYYY-MM-DD`
 * `published` is either `true` or `false`, indicating whether the version has been published or is just available if explicitly requested
    
The helper script will be invoket with two special environment variables that contain the credentials set in [`OS_FIRMWARE_USERNAME`](https://github.com/ccrisan/thingos/wiki/os.conf#os_firmware_username) and [`OS_FIRMWARE_PASSWORD`](https://github.com/ccrisan/thingos/wiki/os.conf#os_firmware_password). The corresponding environment variables are `FW_USERNAME` and `FW_PASSWORD`. The same credentials will be used by the `curl` command to download the OS image from the given URL.

Prerelease versions will only be considered if [`OS_PRERELEASES`](https://github.com/ccrisan/thingos/wiki/os.conf#os_prereleases) is set to `true`.


## Pre-upgrade Scripts

Right before actually writing the partitions that come with the new OS image, the root partition of the new image will be unpacked and all scripts in `/usr/share/pre-upgrade` will be executed, in shell order, if executable. These scripts can be used to prepare the existing system for the upgrade.

The following conditions are met when these scripts are executed:

 * the `boot` and `root` partitions are mounted as read-write and still contain the old OS
 * the new `boot` and `root` partitions are mounted at `${TMP_BOOT_DIR}` and `${TMP_ROOT_DIR}`, respectively
 * all environment variables [defined](https://github.com/ccrisan/thingos/blob/dev/board/common/overlay/sbin/fwupdate#L34) in `fwupdate` are available
 * all environment variables from [[os.conf|os.conf]] and [[version|version]] are available
 
If a script returns a non-zero exit code, the upgrade process is aborted.


## Post-upgrade Scripts

Using the contents of the files `/etc/version` and `/data/etc/version`, the OS can detect if the firmware has been updated and can execute a series of scripts called *post-upgrade scripts*. Knowing that the data partition is not updated by the firmware update mechanism, these can be used to apply any migrations required for the data partition to properly function with the new version.

Post-upgrade scripts live in `/usr/share/post-upgrade` and must have the name `<version>.sh` (e.g. `3.14.15-beta.2.sh`). The [`S14postupgrade`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S14postupgrade) init script will check if system version higher than the one on the data partition and will run all post-upgrade scripts that correspond to versions higher than the data version, one by one, in order.

If the file `/usr/share/post-upgrade/post-upgrade.sh` is present and executable, it will be executed after each upgrade.

Normally post-upgrade scripts do not require a network connection and are executed as early as possible. If however some of your post-upgrade scripts require a network connection, just add a `-net` suffix to the filename and the [`S42postupgradenet`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S42postupgradenet) will execute it right after the network connection is established. For example, `3.14.15-beta.2-net.sh` and `post-upgrade-net.sh` will be executed with a network connection.

All output from upgrade scripts goes to `/var/log/post-upgrade.log`.


## Partition Sizes

The minimum required free space on the data partition is set to 500MB; it is needed to download and extract the firmware image. The upgrade process will be aborted if free space is not enough.

If the new *boot* or *root* partitions are different (normally larget) than the current ones, the upgrade mechanism will try to reallocate them within the available remaining space. With the default size and offset settings, the boot partition can grow up to approximately `100MB`, while the root partition can grow up to `900MB`. The upgrade process will be aborted if unallocated space is not enough for partition growth.

For more details on partitions, see [Partitions](https://github.com/ccrisan/thingos/wiki/Partitions).


## Rebuilding Initramfs Images

Initramfs images differ from board to board. Each board has its own initramfs image configuration file that has to be used with BuildRoot just like the configuration for the board OS image. These initramfs configuration files live in `configs/<board>_initramfs_defconfig`. For a Raspberry PI board you would run the following command to rebuild the initramfs image:

    ./build.sh raspberrypi initramfs

The resulted image is automatically copied to `board/<board>` directory and will overwrite the existing initramfs image.
