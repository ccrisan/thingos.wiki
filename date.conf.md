## File Location And Role

The file can be found at `/data/etc/date.conf`. At first boot, it is created from the template file `/boot/date.conf`, if present, or otherwise from [`/etc/date.conf`](https://github.com/ccrisan/motioneyeos/blob/master/board/common/overlay/etc/date.conf).

The file contains settings that control how the system time is updated.

## File Format

This is a simple shell script that should contain only `name="value"` lines. The file is *sourced* by the date init script.

## Available Variables

##### `date_timeout`

Determines the timeout, in seconds, used to wait for a response from the date/time server, when synchronizing the system time. Defaults to `10`.

##### `date_method`

Determines the method (protocol) used to synchronize the system time. Possible values are `http` and `ntp`. Defaults to `http`.

##### `date_host`

Sets the HTTP server (and optionally port) to use when `date_method` is set to `http`. Defaults to `google.com:80`.

##### `date_interval`

Sets the interval of time, in seconds, at which the system time will be updated, when `date_method` is set to `http`. Defaults to `900`.

##### `date_ntp_server`

Sets the NTP server to use when `date_method` is set to `ntp`. Defaults to `0.pool.ntp.org`.
