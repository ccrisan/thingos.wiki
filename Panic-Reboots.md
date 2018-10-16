### Panic Action Triggers

Panic reboots are abnormal system reboots caused by various services that are malfunctioning. These services are usually started via init scripts in [`/etc/init.d`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d).

An init script may trigger the panic action (that defaults to rebooting the system) at startup, when it considers that the underlying service failed to start but it was mandatory for a good functioning of the system.

Init scripts may also monitor their services using a background watch subprocess; the monitoring subprocess may decide that the underlying service ceased to work correctly and thus triggers the panic action.

### Panic Sources

When calling the panic action, each service should specify a panic source as argument. Panic sources are usually (close to) the script names; for example, the [`/etc/init.d/S40network`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/init.d/S40network) script, when fails, will call the panic action with source set to `network`.
