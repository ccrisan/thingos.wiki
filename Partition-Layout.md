### Partitions

thingOS uses three partitions:

* a *boot* partition, FAT32, about 20M, mounted read-only at `/boot`
* a *root* partition, EXT4, about 180M, mounted read-only at `/`
* a *data* partition, EXT4, fills up the entire remaining card space, mounted read-write at `/data`

### Read-only Mounts

The *boot* and *root* partitions are normally mounted read-only to reduce the chances of filesystem corruptions. If you really want to edit stuff on these partitions, run the following commands to make them writable:

    mount -o remount,rw /
    mount -o remount,rw /boot

If the [os_debug](https://github.com/ccrisan/thingos/wiki/os.conf#os_debug) variable is set to `true`, these partitions are automatically mounted as read-write at boot, to allow debugging.

Keep in mind that *boot* and *root* partitions are both overwritten when performing a firmware update (except for some board-specific files which are preserved). 

### The Data Partition

The *data* partition is created and formatted at first boot in such a way that it fills up all remaining space on the SD card.

The *data* partition contains all the editable configuration files, logs and all other files that need to be persisted. This is the only partition on the SD card that is normally writable. Wiping out the *data* partition is equivalent to a *factory reset*.
