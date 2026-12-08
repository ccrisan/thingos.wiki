## File Location And Role

All of these files are sourced, in this order: `/etc/captive-portal.conf`, `/data/etc/captive-portal.conf` and `/boot/captive-portal.conf`. Settings in later files override earlier ones.

The file holds the captive portal settings. The captive portal is a Wi-Fi access point that lets users set up a new unit. It is handled by the [`S44captiveportal`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/S44captiveportal) init script. The script builds its own `hostapd` and `dnsmasq` configs from this file. It runs both daemons only while the portal is up:
 * the portal starts at boot only if the unit hasn't been configured yet
 * it stops after a timeout
 * all DNS queries are redirected to the unit

**Note** that the `hostapd` and `dnsmasq` packages are not enabled by default in thingOS. You'll need to enable both in your configurations to have this functionality.

**Note** that the captive portal won't start if a [[hostapd.conf]] or a [[dnsmasq.conf]] is present. Those files start always-on services. Use one or the other.

## File Format

This is a simple shell script that should contain only `NAME="value"` lines. The file is *sourced* by the `S44captiveportal` init script. `S40network` and `S41netwatch` also source it, to skip network checks while the unit is not configured.

Values may use `${var}` placeholders. You can use any variables set by [`/etc/init.d/base`](https://github.com/ccrisan/thingos/blob/main/board/common/overlay/etc/init.d/base), which include all [[os.conf]] variables and others such as `OS_PREFIX` and `BOARD_SN`.

## Available Variables

##### `CAPTIVE_PORTAL_ENABLED`

Set to `true` to enable the captive portal functionality. Defaults to `false`.

##### `CAPTIVE_PORTAL_TIMEOUT`

Indicates the timeout in seconds to wait for a client to connect to the captive portal, before stopping the captive portal. A client counts as connected once it gets a DHCP lease. Defaults to `0` which keeps the captive portal enabled indefinitely.

##### `CAPTIVE_PORTAL_TIMEOUT_REBOOT`

If set to `true`, will reboot the system on captive portal timeout, instead of stopping the captive portal. Defaults to `false`.

##### `CAPTIVE_PORTAL_CONFIGURED_CMD`

Sets a command to be executed to determine whether the unit has already been configured or not. A `0` exit code indicates a configured unit. When a unit has been configured, the captive portal will not be automatically started. By default, this variable is unset, which will skip the initial configuration test and leave the captive portal stopped.

This variable is commonly set to `ip route | grep -q default` to trigger the captive portal when there's no default route (basically when there's no network connection).

##### `CAPTIVE_PORTAL_START_GPIO`

Indicates the GPIO number of a button to be pushed (and held) to start/stop the captive portal. Unset by default.

##### `CAPTIVE_PORTAL_START_INPUT`

Indicates the input device of a button to be pushed (and held) to start/stop the captive portal (e.g. `event0` for `/dev/input/event0`). Unset by default.

##### `CAPTIVE_PORTAL_START_LEVEL`

Indicates the active logic level of the captive portal start button. Defaults to `1`.

##### `CAPTIVE_PORTAL_START_HOLD_SECONDS`

Indicates the time (in seconds) for the button to be held pressed in order for the captive portal to be started/stopped. Defaults to `5`.

##### `CAPTIVE_PORTAL_IFACE`

The Wi-Fi interface of the access point. Defaults to `${OS_AP}`.

##### `CAPTIVE_PORTAL_SSID`

The network name of the access point. Defaults to `${OS_PREFIX}-${BOARD_SN}`.

##### `CAPTIVE_PORTAL_PSK`

The key of the access point, using WPA2. It must have 8 to 63 characters, otherwise the portal won't start. Leave it empty for an open access point. Empty by default.

##### `CAPTIVE_PORTAL_IP`

The IP address of the unit on the access point, with a `/24` netmask. All DNS queries resolve to this address. Defaults to `192.168.27.1`.

##### `CAPTIVE_PORTAL_DHCP_RANGE`

The `dhcp-range` given to `dnsmasq`. It must be in the same subnet as `CAPTIVE_PORTAL_IP`. Defaults to `192.168.27.50,192.168.27.150,24h`.

## Runtime Files

While the portal is up, `/var/run/captive-portal/` holds the generated configs, the pid files, the DHCP lease file and a `running` flag file. Other scripts can check for `/var/run/captive-portal/running` to see if the portal is up. The folder is removed when the portal stops.

The daemons log to `/var/log/hostapd.log` and `/var/log/dnsmasq.log`.

## Example

The following starts the portal at boot when there is no default route. The portal stops after 2 minutes if no client connects:

    CAPTIVE_PORTAL_ENABLED=true
    CAPTIVE_PORTAL_CONFIGURED_CMD="ip route | grep -q default"
    CAPTIVE_PORTAL_TIMEOUT=120
    CAPTIVE_PORTAL_PSK=12345678
