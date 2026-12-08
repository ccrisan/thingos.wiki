## File Location And Role

The following files are tested in this order and the first one that is found will be used to configure the `dnsmasq` daemon:
 * `/data/etc/dnsmasq.conf`
 * `/boot/dnsmasq.conf`
 * `/etc/dnsmasq.conf`

The file is not present by default and should be created by the user, if `dnsmasq` is needed.

If the file is present, the [dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html) daemon will be started to make your system act as a *DHCP server* (and other possible dnsmasq functionalities).

**Note** that `dnsmasq` package is not enabled by default in thingOS. You'll need to enable it in your configurations to have this functionality.

The file always starts `dnsmasq`, as a plain service. The captive portal does not use this file, and won't start while it is present. For an access point that only runs while the unit is not configured, use [[captive-portal.conf]] and don't create this file.

The init script gives the `interface=` interface the `.1` address of the `dhcp-range` subnet (e.g. `192.168.27.1`).

## File Format

[Here](http://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html#lbAF) are some details on the file format.

The file is first preprocessed and any environment variables of the form `$var` or `${var}` are replaced. You can use any variables exported by [`/etc/init.d/base`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/base), which include all [[os.conf]] variables and others such as `HOSTNAME`, `BOARD_SN` and `BOARD_NAME`.

## Example

Following is a simple example of a dnsmasq configuration that will enable the DHCP server on the `${OS_AP}` interface, offering IP addresses in the range of `192.168.27.50` to `192.168.27.150`, valid for 24 hours:

    interface=${OS_AP}
    dhcp-range=192.168.27.50,192.168.27.150,24h
    dhcp-leasefile=/var/lib/dnsmasq.leases
