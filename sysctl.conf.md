## File Location And Role

The following paths are searched: `/etc/sysctl.conf`, `/data/etc/sysctl.conf` and `/boot/sysctl.conf`, in this order.

They are used to configure the kernel parameters at runtime.

The `sysctl` service will be run twice, once by [`/etc/init.d/S10sysctl`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S10sysctl) and then later by [`/etc/init.d/S79sysctl`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S79sysctl) to cover any key that were missing at first run.

## File Format

See [this](http://man7.org/linux/man-pages/man5/sysctl.conf.5.html) for details.