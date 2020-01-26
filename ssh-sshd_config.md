## File Location And Role

The `sshd_config` file is used to configure the SSH server. A system-provided configuration file is present by default at [`/etc/ssh/sshd_config`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/ssh/sshd_config). If removed during thingOS customization, the SSH server will not be started.

A user-provided configuration file can be placed at `/data/etc/ssh/sshd_config`. It will be merged with the system-provided one by [`S60sshd`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S60sshd) when configuring the SSH server.

## File Format

See [SSH Server Configuration](https://www.ssh.com/ssh/sshd_config) for file format and available options.
