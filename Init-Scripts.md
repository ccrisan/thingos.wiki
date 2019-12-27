### How They Work

Init scripts are simple shell scripts that live in `/etc/init.d`. There's no dependency management, they are just run in alphabetical order. Naming of these scripts is therefore, important.

The scripts have the following naming convention:

    S<XY><service_name>

`S` is a fixed letter, `XY` is a number of two digits (from `00` to `99`) that dictates the order and `service_name` is the name given to the service. For example, `S35wifi` will start the WiFi service before `S43firewall` will start the firewall.

Init scripts work with a command line argument, which represents the internal command supplied to the script. The following commands are supported by most scripts:

    * `start` - mandatory for all init scripts, starts the corresponding service
    * `stop` - supported by most init scripts, stops the corresponding service
    * `restart` - supported by init scripts that have a `stop` command, internally runs a `stop` followed by a `start`
    * `reload` - supported by some init scripts, tries to reload the service configuration without a full restart

At startup, [`/etc/init.d/rcS`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/rcS) runs each of these scripts in order, with the `start` command.

At shutdown, [`/etc/init.d/rcK`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/rcK) runs each of these scripts in reverse order, with the `stop` command.

Needles to say that init scripts must be executable.

### Manual Control

### Writing An Init Script
