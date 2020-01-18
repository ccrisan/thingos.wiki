### About

SSH can be used to remotely log in to the device. If you're familiar with Linux, you'll find the command line offered by thingOS suitable for tweaking the OS, debugging or simply exploring the internals.

### Credentials

##### Username & Password

By default, `root` is the only user that is available for login (with its `admin` alias). At boot, its password is empty. You should make the necessary steps to set a root password as soon as you've booted up your system. See [[User Accounts]] for more details.

##### SSH Key

The SSH server uses [`/etc/sshd_config`](https://github.com/ccrisan/thingos/blob/dev/board/common/overlay/etc/sshd_config) as configuration file, which sets the unique authorized keys file path to `/data/etc/ssh_authorized_keys`.

First, ensure you have your SSH private/public key pair, *on your laptop* (assuming you run Linux):

    $ test -f ~/.ssh/id_rsa.pub || ssh-keygen

Then transfer your public key to the device:

    $ ssh-copy-id root@your_device

Alternatively, just copy the contents of your laptop's `~/.ssh/id_rsa.pub` to the device's `/data/etc/authorized_keys`.

### Command Line

### SSH Client