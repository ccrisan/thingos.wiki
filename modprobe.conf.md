## File Location And Role

The file lives at `/data/etc/modprobe.conf`. It's not present by default and should be created by the user, if some kernel modules must be loaded with custom parameters or they need to be blacklisted. The file is used to extend the existing system file [`/etc/modprobe.d/modprobe.conf`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/modprobe.d/modprobe.conf).

## File Format

The standard `modprobe.conf` directives are supported. The most notable ones are `options` and `blacklist`:

    options 8192cu rtw_power_mgnt=0 rtw_enusbss=0
    blacklist pcspkr
