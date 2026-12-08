thingOS comes with many useful services:

* [WiFi](#wifi)
* [WiFi Access Point](#wifi-access-point)
* [Bluetooth](#bluetooth)
* [3G/4G Modem](#3g-4g-modem)
* [DHCP Server](#dhcp-server)
* [Date/Time](#date-time)
* [SSH Server](#ssh-server)
* [Cron Daemon](#cron-daemon)
* [Logrotate](#logrotate)
* [Syslog](#syslog)
* [Automount](#automount)
* [DBus](#dbus)
* [Firewall](#firewall)
* [FTP Server](#ftp-server)
* [Samba](#samba)
* [MongoDB](#mongodb)
* [Redis](#redis)
* [PostgreSQL](#postgresql)
* [Dynamic DNS](#dynamic-dns)
* [HTTPS](#https)
* [Docker](#docker)

---


## WiFi

The wireless connection is handled by the `wpa_supplicant` daemon. The [`S35wifi`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S35wifi) init script starts and monitors the wireless connection, if a wireless network is configured in [`wpa_supplicant.conf`](https://github.com/ccrisan/thingos/wiki/wpa_supplicant.conf).


## WiFi Access Point

The wireless access point is handled by the `hostapd` daemon. The [`S44hostapd`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S44hostapd) init script starts the daemon, if the [`hostapd.conf`](https://github.com/ccrisan/thingos/wiki/hostapd.conf) configuration file is present.

For a captive portal that only runs while the unit is not configured, see the [`S44captiveportal`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S44captiveportal) init script and [`captive-portal.conf`](https://github.com/ccrisan/thingos/wiki/captive-portal.conf).

Keep in mind however that:

 * your WiFi adapter (driver) may not support the AP mode and may simply not work with `hostapd`
 * wireless drivers are known to be less stable and less reliable when acting as an access point than when used as a client (station)
 * the actual throughput when using such an AP is often less than that of a regular wireless router

**Note** that `hostapd` package is not enabled by default in thingOS.


## Bluetooth

The init script [`S37bluetooth`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S37bluetooth) that takes care of initializing the Bluetooth stack. 

The [`bluetooth.conf`](https://github.com/ccrisan/thingos/wiki/bluetooth.conf) file is used to configure the bluetooth stack.

**Note** that `bluez-utils 5.x` package is not enabled by default in thingOS.


## 3G/4G Modem

TODO


## DHCP Server

The DHCP server is handled by the `dnsmasq` daemon. The [`S45dnsmasq`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S45dnsmasq) init script starts the daemon, if the [`dnsmasq.conf`](https://github.com/ccrisan/thingos/wiki/dnsmasq.conf) configuration file is present.

The captive portal runs its own `dnsmasq`, configured by [`captive-portal.conf`](https://github.com/ccrisan/thingos/wiki/captive-portal.conf).

**Note** that `dnsmasq` package is not enabled by default in thingOS.


## Date/Time

Unless your board has a [[RTC module|Add-A-RTC-Module]], the system date/time is set at boot and then regularly updated using the network connection. This is done via the [`S50date`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S50date) init script. Either NTP or simple HTTP requests can be used to synchronize the time. See [[date.conf]] for configuration.


## SSH Server

If you need remote acess to your board, [`S60sshd`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S60sshd) will start the SSH daemon. Authorized keys should be put in `/data/etc/ssh_authorized_keys`. The host keys are generated at first run and kept in `/data/etc`. SFTP also available. The SSH daemon can be configured by editing [`/etc/sshd_config`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/sshd_config).


## Cron Daemon

The cron daemon included by default with thingOS is the one embedded in BusyBox. It is started at boot by [`S51crond`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S51crond).

Two instances are started: one for the system configuration ([`/etc/crontabs`](https://github.com/ccrisan/thingos/tree/main/board/common/overlay/etc/crontabs)) and one for the "user" configuration (`/data/etc/crontabs`).

The standard `crontab -e` command can be used to edit the "user" cron configuration.


## Logrotate

Logrotate is run daily and will rotate all files matching `/var/log/.*log` as soon as their size goes above 10MB, keeping 9 rotated versions. This behavior can be configured by editing [`/etc/logrotate.conf`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/logrotate.conf).


## Syslog

Syslog is started via the [`S05syslog`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S05syslog) and can be configured by editing [`/etc/syslog.conf`](https://github.com/ccrisan/thingos/tree/main/board/common/overlay/etc/syslog.conf). System logging goes to `/var/log/messages`.


## Automount

External drives are automatically mounted using the UDev rule [`/etc/udev/rules.d/61-usb-storage.rules`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/udev/rules.d/61-usb-storage.rules). A mount target is automatically created in `/data/media` and will have the name of the storage device. Supported filesystems are EXT2/3/4, VFAT and NTFS.


## DBus

The DBus daemon is started by [`S30dbus`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S30dbus) and uses the [`/etc/dbus-1/system.conf`](https://github.com/ccrisan/thingos/tree/main/board/common/overlay/etc/dbus-1/system.conf) file for configuration.


## Firewall

The firewall is handled by the `iptables` command. The [`S43firewall`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S43firewall) init script starts the firewall, if the [`firewall.sh`](https://github.com/ccrisan/thingos/wiki/firewall.sh) configuration file is present.


## FTP Server

The FTP server is handled by the `proftpd` daemon. The [`S61proftpd`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S61proftpd) init script starts the daemon, if the [`proftpd.conf`](https://github.com/ccrisan/thingos/wiki/proftpd.conf) configuration file is present.

**Note** that `proftpd` package is not enabled by default in thingOS.


## Samba

The SMB server functionality is handled by the `samba` package. The [`S62smb`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S62smb) init script starts the daemon, if the [`smb.conf`](https://github.com/ccrisan/thingos/wiki/smb.conf) configuration file is present.

**Note** that `samba` package is not enabled by default in thingOS.


## MongoDB

The [`S70mongod`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S70mongod) init script starts the daemon, if the [`mongodb.conf`](https://github.com/ccrisan/thingos/wiki/mongodb.conf) configuration file is present.

**Note** that `mongodb` package is not enabled by default in thingOS.


## Redis

The [`S71redis`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S71redis) init script starts the daemon, if the [`redis.conf`](https://github.com/ccrisan/thingos/wiki/redis.conf) configuration file is present.

**Note** that `redis` package is not enabled by default in thingOS.


## PostgreSQL

The [`S72postgresql`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S72postgresql) init script starts the daemon.

**Note** that `postgresql` package is not enabled by default in thingOS.


## Dynamic DNS

A script can be configured to automatically update a DNS record upon boot and at regular intervals. This allows you to access your system via a dynamic DNS domain name. See [Dynamic DNS](https://github.com/ccrisan/thingos/wiki/dynamic-dns) for more details.


## HTTPS

The system can be configured to automatically install and update SSL certificates provided by [Let's Encrypt](https://letsencrypt.org/). See [HTTPS](https://github.com/ccrisan/thingos/wiki/https) for more details.

## Docker

The [`S60dockerd`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S60dockerd) init script starts the docker engine daemon.
The [`S80dockercompose`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S80dockercompose) init script starts a docker-compose project, if the [`docker-compose.yml`](https://github.com/ccrisan/thingos/wiki/docker-compose.yml) configuration file is present.

**Note** that the following packages are not enabled by default in thingOS and must be enabled for docker/docker-compose to work: `docker-cli`, `docker-engine`, `docker-compose` and `fuse-overlayfs`.
