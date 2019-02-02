## File Location And Role

The following paths are searched: [`/etc/modprobe.d/modprobe.conf`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/modprobe.d/modprobe.conf), `/boot/modprobe.conf` and `/data/etc/modprobe.conf` and used if present. They can be used load some kernel modules with custom parameters or to be blacklisted.

## File Format

The standard `modprobe.conf` directives are supported. The most notable ones are `options` and `blacklist`:

    options 8192cu rtw_power_mgnt=0 rtw_enusbss=0
    blacklist pcspkr
