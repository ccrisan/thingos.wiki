## File Location And Role

The `ssh/config` file is used to configure the SSH client. There is no default system-provided configuration file.

A user-provided configuration file can be placed at `/data/etc/ssh/config` and will be used by the `root` (`admin`) account. This is possible due to the fact that `/root/.ssh` is a symlink to `/data/etc/ssh`.

## File Format

See [SSH Config File](https://www.ssh.com/ssh/config) for file format and available options.
