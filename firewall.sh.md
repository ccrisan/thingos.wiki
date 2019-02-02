## File Location And Role

The file lives at `/data/etc/firewall.sh`. It can be provisioned using `/boot/firewall.sh` and uses `/etc/firewall.sh` as a default. The file is not present by default and should be created by the user, if a firewall is needed.

If the file is present, it will be executed, assuming it contains [iptables](http://ipset.netfilter.org/iptables.man.html) commands.

## File Format

The file is a shell script that should contain `iptables` commands.

## Example

The following firewall script blocks access to the system on all ports except `22` and `80`, as well as ping:

    #!/bin/bash

    # default policies
    iptables -t filter -P INPUT DROP
    iptables -t filter -P OUTPUT ACCEPT
    iptables -t filter -P FORWARD ACCEPT

    # locally originating
    iptables -t filter -A INPUT -i lo -j ACCEPT

    # established
    iptables -t filter -A INPUT -m state --state established,related -j ACCEPT

    # inbound traffic
    iptables -t filter -A INPUT -p tcp --dport 22 -j ACCEPT
    iptables -t filter -A INPUT -p tcp --dport 80 -j ACCEPT
    iptables -t filter -A INPUT -p icmp -j ACCEPT

