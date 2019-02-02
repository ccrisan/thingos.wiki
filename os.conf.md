## File Location And Role

The following paths are searched: [`/etc/os.conf`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/os.conf), `/data/etc/os.conf` and `/boot/os.conf`, in this order, and sourced in for all init scripts, through [`/etc/init.d/os_conf`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/os_conf).

These files contain settings that affect the functioning of the entire operating system.

## File Format

This is a simple shell script that should contain only `NAME="value"` lines.

## Available Variables

##### `os_debug`

If set to `true`, enables verbose logging and various debugging options. Defaults to `false`.

##### `os_prereleases`

If set to `true`, the system will consider prereleases/beta versions when checking for updates. Defaults to `false.

##### `os_tty_login`

Determines the tty to be used as a login console (used for debugging purposes). The default value depends on the board, but it usually is either `tty1` or `ttyS0`.

##### `os_eth`

Determines the name of the ethernet (wired) network interface. Defaults to `eth0`.

##### `os_wlan`

Determines the name of the WiFi (wireless) network interface. Defaults to `wlan0`.

##### `os_ppp`

Determines the name of the mobile network (modem) interface. Defaults to `ppp0`.

##### `os_networkless`

When `true`, the system won't start any services that depend on (require) a network connection. Defaults to `false`.

##### `os_country`

Represents the country and is currently used for selecting the wireless regulatory domain. The value must be given as an ISO3166 alpha2 (two letters) country code. Defaults to `US`.

##### `os_firmware_method`

Indicates the firmware updating method. Currently supported methods are `github` and `bitbucket`. Defaults to `github`. See [[Firmware Updates]] for more details.

##### `os_firmware_repo`

Points to the firmware repository. This should normally have the form *username/repo*. Defaults to `ccrisan/thingos`. See [[Firmware Updates]] for more details.

##### `os_firmware_username`

Indicates a username to be used to authenticate with the firmware repository. Defaults to empty string (i.e. no username). See [[Firmware Updates]] for more details.

##### `os_firmware_password`

Indicates a password to be used to authenticate with the firmware repository. Defaults to empty string (i.e. no password). See [[Firmware Updates]] for more details.
