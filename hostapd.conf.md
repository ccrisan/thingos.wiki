## File Location And Role

The file lives at `/data/etc/hostapd.conf`. It can be provisioned using `/boot/hostapd.conf` and uses `/etc/hostapd.conf` as a default. The file is not present by default and should be created by the user, if hostapd is needed.

If the file is present, the [hostapd](https://w1.fi/hostapd/) daemon will be started to enable the *WiFi access point* on your system.

**Note** that `hostapd` package is not enabled by default in thingOS. You'll need to enable it in your configurations to have this functionality.

See also [[captive-portal.conf]].

## File Format

The file format and available options can be seen [here](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf).

## Example

Following is a simple example of a hostapd configuration that will create an access point with network name `myssid`, key `12345678` and WPA2 encryption, on channel 1:

    ssid=myssid  # Use "%h" for hostname
    wpa_passphrase=12345678
    wpa=2
    wpa_key_mgmt=WPA-PSK
    interface=ap0  # Use "%i" for default OS_AP interface
    channel=1
    driver=nl80211
    hw_mode=g
    ieee80211n=1
    ieee80211ac=1