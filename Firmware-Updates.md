### Topics:

* [Prerequisites](#prerequisites)
* [Preparing Your Repo](#preparing-your-repo)
* [Synchronizing thingOS Changes](#synchronizing-thingos-changes)
* [Customization](#customization)
* [Building](#building)
* [Installing](#installing)
* [Committing](#committing)
* [First Boot](#first-boot)

***

### How It Works

The firmware update process is divided into five successive steps:

##### Downloading The New OS Image Archive

    The very first thing the update process does is to make sure there's enough space on the SD card. The process will stop immediately unless there are at least 500MB available on the data partition
    
    The `os_firmware_*` settings from [`os.conf`](https://github.com/ccrisan/thingos/wiki/os.conf#os_firmware_method) are used to determine the version listing script that tells us where the OS images live (see [Version Listing Scripts](#version-listing-scripts below)). 

    The board type from `/etc/board` and the given version string are used to determine which of the available listed versions will be used and from which URL the archive will be downloaded.
    
    The archive file is downloaded in the `/data/.fwupdate` folder, using `curl`.

##### Extracting The OS Image Archive

    The OS image archive needs to be extracted before it can be used. It contains the entire disk image that's going to be written to the SD card, compressed using gzip. During this step, the file is decompressed using `gunzip`.

##### Flashing Boot Partition

    First off we make a backup of the root partition in `/data/.fwupdate/old_boot`. We need this backup for preserving some settings that live on the boot partition and need to be kept across upgrades.

    Then we make sure the system isn't rebooted during update (at least not internally), by temporarily renaming the `/sbin/reboot` file to `/sbin/reboot.bak`. Scripts and watchdogs that use this command to reboot the system won't be able to do it.

    The full OS image contains two partitions: the *boot* partition and the *root* partition. During this step, only the boot partition is written. It is unmounted and then flashed using `dd`. `fdisk` is used to determine the partition offset inside the disk image.
    
    The last part of this step is restoring boot configuration. After the boot partition is remounted, if the file `/usr/libexec/fw-restore-boot-cfg` is present, it is executed with the boot backup directory as argument. The script is responsible for effectively restoring files and/or contents inside files from the old boot directory to the new one. This file is board-specific and may be missing for some boards.
    
##### Preparing For Initramfs

    The boot partition is remounted read-write so that boot configuration can be tweaked. The board-specific shell script `/usr/libexec/fw-prepare-boot` is executed then and it is expected to prepare the boot configuration so that it after reboot, the firmware update initramfs will be used.
    
    The system is then rebooted.
    
##### Flashing Root Partition

    The board-specific initramfs image file that is present on the boot partition is now used to assure an in-memory root filesystem so that the actual root partition can be safely overwritten.
    
    The special [`init`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay-initramfs/init) script on the initramfs partition is executed. It starts by mounting the required pseudo-filesystems, the *boot* and the *data* partitions.
    
    If the optional, board-specific file `/prepare_initramfs` is present on the initramfs image, it is executed to help preparing the board ramfs environment.
    
    Then the root partition is written from the disk image on the data partition, using the `dd` command.
    
    Finally, the board-specific `/remove_initramfs` shell script is executed to commute the boot configuration back to normal (that is, straight to the OS, using the disk root filesystem).
    
    The system is the rebooted.

### The `fwupdate` Command

The firmware update process is controlled via one single shell script called [`fwupdate`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/sbin/fwupdate). 

### Version Listing Scripts

The shell script [`list-versions-github`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/usr/libexec/list-versions-github), for example, will give details about all available versions for all supported boards.

### Post-Upgrade Scripts

### Rebuilding Initramfs Images
