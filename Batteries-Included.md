thingOS comes with many services that are commonly found in a Linux distro:

* [WiFi](#wifi)
* [WiFi Access Point](#wifi-access-point)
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

### WiFi Access Point

### Bluetooth

The init script [`S37bluetooth`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S37bluetooth) that takes care of initializing the Bluetooth stack has been included with thingOS. The BlueZ 5 packages are enabled by default, together with the required command line tools.

The [`bluetooth.conf`](https://github.com/ccrisan/thingos/wiki/bluetooth.conf) file is used to configure the bluetooth stack.

### 3G/4G Modem

### Date/Time

### SSH Server

### Cron Daemon

The cron daemon included by default with thingOS is the one embedded in BusyBox. It is started at boot by [`S51crond`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S51crond).

Two instances are started: one for the system configuration ([`/etc/crontabs`](https://github.com/ccrisan/thingos/tree/master/board/common/overlay/etc/crontabs)) and one for the "user" configuration (`/data/etc/crontabs`).

The standard `crontab -e` command can be used to edit the "user" cron configuration.

### Logrotate

### Syslog

### Udev

### DBus