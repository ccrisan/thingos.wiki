## File Location And Role

The file can be found at `/data/etc/watch.conf`. At first boot, it is created from the template file `/boot/watch.conf`, if present, or otherwise from [`/etc/watch.conf`](https://github.com/ccrisan/motioneyeos/blob/master/board/common/overlay/etc/watch.conf).

The file contains settings that control how various components of the system (such as services or network connectivity) are watched over.

## File Format

This is a simple shell script that should contain only `name="value"` lines. The file is *sourced* by many init scripts.

## Available Variables

##### `link_watch`

Enables or disables watching over the network links. Defaults to `true`.

##### `link_watch_timeout`

Determines the timeout, in seconds, after which a network link that goes down will cause a system reboot. Defaults to `20`.

##### `ip_watch`

Enables or disables a watch routine that makes sure all configured network interfaces have an IP address. Defaults to `true`.

##### `ip_watch_timeout`

Determines the timeout, in seconds, after which a network that has lost its IP address will cause a system reboot. Defaults to `40`.

##### `netwatch_host`

When set, this variable determines the host used to test the TCP connectivity. When unset, the netwatch mechanism is disabled. This is unset by default.

##### `netwatch_port`

Determines the destination TCP port to be used by the netwatch mechanism. This is unset by default.

##### `netwatch_retries`

Determines the number of retries in case of a TCP connection failure, when using the netwatch mechanism, after which the system will reboot. Defaults to `3`.

##### `netwatch_timeout`

Determines the timeout, in seconds, to wait for a successful TCP connection establishment, when using the netwatch mechanism. Defaults to `5`.

##### `netwatch_interval`

Determines the interval, in seconds, at which the netwatch test will be run. Defaults to `20`.

##### `meyewatch_disable`

If set to `true`, disables watching over the motionEye server. Defaults to `false`.

##### `meyewatch_timeout`

Determines the timeout, in seconds, to wait for an answer from the motionEye server, before considering the service dead and rebooting. Defaults to `120`.
