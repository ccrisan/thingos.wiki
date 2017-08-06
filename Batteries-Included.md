thingOS comes with many services that are commonly found in a Linux distro:

* [WiFi](#wifi)
* [Bluetooth](#bluetooth)
* [3G/4G Modem](#3g-4g-modem)
* [Date/Time](#date-time)
* [SSH Server](#ssh-server)
* [Cron Daemon](#cron-daemon)
* [Logrotate](#logrotate)
* [Syslog](#syslog)
* [Udev](#udev)
* [DBus](#dbus)

***

### WiFi

The wireless connection is handled by the `wpa_supplicant` daemon. The [`S35wifi`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S35wifi) init script starts and monitors the wireless connection, if a wireless network is configured in [`wpa_supplicant.conf`](https://github.com/ccrisan/thingos/wiki/wpa_supplicant.conf).

### Bluetooth

### 3G/4G Modem

### Date/Time

### SSH Server

### Cron Daemon

### Logrotate

### Syslog

### Udev

### DBus