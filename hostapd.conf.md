## File Location And Role

The file can be found at `/data/etc/hostapd.conf`. At first boot, it is created from the template file `/boot/hostapd.conf`, if present, or otherwise from `/etc/hostapd.conf`, if present. 

If the file is present, the [hostapd](https://w1.fi/hostapd/) daemon will be started to enable the *WiFi access point* on your system.

**Note** that the `hostapd` package is not enabled by default in thingOS. You'll need to enable it in your configurations to have this functionality.

## File Format

The file format and available options can be seen [here](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf).

## Example

Following is a simple example of a hostapd configuration that will create an access point with network name `myssid`, key `12345678` and WPA2 encryption, on channel 1:

      ssid=myssid
      wpa_passphrase=12345678
      wpa=2
      wpa_key_mgmt=WPA-PSK
      interface=wlan0
      channel=1
      driver=nl80211
      hw_mode=g
      ieee80211n=1
      ieee80211ac=1