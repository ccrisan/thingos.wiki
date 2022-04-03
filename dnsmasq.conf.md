## File Location And Role

The file lives at `/data/etc/dnsmasq.conf`. It can be provisioned using `/boot/dnsmasq.conf` and uses `/etc/dnsmasq.conf` as a default. The file is not present by default and should be created by the user, if dnsmasq is needed.

If the file is present, the [dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html) daemon will be started to make your system act as a *DHCP server* (and other possible dnsmasq functionalities).

**Note** that `dnsmasq` package is not enabled by default in thingOS. You'll need to enable it in your configurations to have this functionality.

## File Format

[Here](http://www.thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html#lbAF) are some details on the file format.

## Example

Following is a simple example of a dnsmasq configuration that will enable the DHCP server on the `wlan0` interface, offering IP addresses in the range of `192.168.27.50` to `192.168.27.150`, valid for 24 hours:

    interface=%i
    dhcp-range=192.168.27.50,192.168.27.150,24h
    dhcp-leasefile=/data/dnsmasq.leases

Add the following line to obtain a captive-portal DNS-level redirect effect:

    address=/#/192.168.27.1

See also [[captive-portal.conf]].
