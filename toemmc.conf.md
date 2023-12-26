## File Location And Role

The file lives at `/boot/toemmc.conf`.

It contains settings used to [automatically flash](https://github.com/ccrisan/thingos/wiki/eMMC-Internal-Memory#autoflashing) an OS from an SD card onto the eMMC internal memory.

## File Format

This is a simple shell script that should contain only `NAME="value"` lines. The file is *sourced* by the [`S01toemmc`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S01toemmc) init script.

## Available Variables

##### `EMMC_DEV`

Represents the destination eMMC device, e.g. `/dev/mmcblk1`.

##### `POST_CMD`

Is a shell command to be run after flashing finished. It could be, for example, an infinite while loop flashing an LED, indicating that the flashing process finished:

    POST_CMD='i=0; while true; do echo ${i} > /sys/class/leds/status_led/brightness; usleep 250000; i=$((1-i)); done'
