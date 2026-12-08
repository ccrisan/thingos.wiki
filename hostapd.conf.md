## File Location And Role

The following files are tested in this order and the first one that is found will be used to configure the `hostapd` daemon:
 * `/data/etc/hostapd.conf`
 * `/boot/hostapd.conf`
 * `/etc/hostapd.conf`

The file is not present by default and should be created by the user, if `hostapd` is needed.

If the file is present, the [hostapd](https://w1.fi/hostapd/) daemon will be started to enable the *Wi-Fi access point* on your system.

At boot, an `apN` interface is created for each `wlanN` interface. So `${OS_AP}` (`ap0` by default) must follow that name. The access point also needs an IP address. Use a [[dnsmasq.conf]] or a static IP for that.

**Note** that `hostapd` package is not enabled by default in thingOS. You'll need to enable it in your configurations to have this functionality.

The file always starts `hostapd`, as a plain service. The captive portal does not use this file, and won't start while it is present. For an access point that only runs while the unit is not configured, use [[captive-portal.conf]] and don't create this file.

## File Format

The file format and available options can be seen [here](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf).

The file is first preprocessed and any environment variables of the form `$var` or `${var}` are replaced. You can use any variables exported by [`/etc/init.d/base`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/base), which include all [[os.conf]] variables and others such as `HOSTNAME`, `BOARD_SN` and `BOARD_NAME`.

## Example

Following is a simple example of a hostapd configuration that will create an access point with network name `${OS_PREFIX}-${BOARD_SN}`, key `12345678` and WPA2 encryption, on channel 1, on the `${OS_AP}` interface:

    ssid=${OS_PREFIX}-${BOARD_SN}
    wpa_passphrase=12345678
    wpa=2
    wpa_key_mgmt=WPA-PSK
    interface=${OS_AP}
    channel=1
    driver=nl80211
    hw_mode=g
    ieee80211n=1
    ieee80211ac=1