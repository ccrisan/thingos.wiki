## File Location And Role

The following paths are searched: `/etc/captive-portal.conf`, `/data/etc/captive-portal.conf` and `/boot/captive-portal.conf`, in this order, and sourced in.

The file contains settings for the captive portal functionality. If `hostapd` and `dnsmasq` are configured on the system, enabling the captive portal will determine them to function together like a captive portal:
 * they will be started at boot only if the system hasn't been configured yet
 * they will be automatically stopped after a timeout
 * `dnsmasq` will be configured to redirect all DNS queries to the unit

## File Format

This is a simple shell script that should contain only `NAME="value"` lines. The file is *sourced* by the `hostapd` and `dnsmasq` init scripts to configure a captive-portal experience.

## Available Variables

##### `CAPTIVE_PORTAL_ENABLED`

Set to `true` to enable the captive portal functionality. Defaults to `false`.

##### `CAPTIVE_PORTAL_TIMEOUT`

Indicates the timeout in seconds to keep the captive portal enabled at boot. Defaults to `0` which keeps the captive portal enabled indefinitely.

##### `CAPTIVE_PORTAL_CONFIGURED_CMD`

Sets a command to be executed to determine whether the unit has already been configured or not. A `0` exit code indicates a configured unit. When a unit has been configured, the captive portal will not be automatically started. By default, this variable is unset and no check is being done.

##### `CAPTIVE_PORTAL_CONFIGURED_INTERVAL`

If this variable is set to a non-zero value, the command specified by `CAPTIVE_PORTAL_CONFIGURED_CMD` will be run periodically at regular intervals indicated by this variable (in seconds). After running `CAPTIVE_PORTAL_CONFIGURED_CMD`:

 * if the unit is found unconfigured, the captive portal will be started automatically, if stopped
 * if the unit is found configured, the captive portal will be stopped automatically, if started

If this variable is set to a non-zero value, `CAPTIVE_PORTAL_TIMEOUT` is ignored and the captive portal will not be stopped after a timeout.

If `CAPTIVE_PORTAL_CONFIGURED_CMD` is unset, this variable is ignored.

The default value is `0`, which disables periodic configuration checks (the check will only be done once, at boot).
