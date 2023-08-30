# Hypervisor

## Without VxLAN

Bond setup:

```bash
nmcli connection add con-name bond0 type bond ifname bond0 bond.options "mode=802.3ad,miimon=100,lacp_rate=fast,xmit_hash_policy=layer2,ad_select=bandwidth" ethernet.mtu 9000 ipv4.method disabled ipv6.method disabled
nmcli connection add con-name mgmt0 type ethernet ifname mgmt0 master bond0 ethernet.mtu 9000
nmcli connection add con-name mgmt1 type ethernet ifname mgmt1 master bond0 ethernet.mtu 9000
nmcli connection up mgmt1
nmcli connection up mgmt0
```

HMN setup:

```bash
nmcli connection add con-name bond0.hmn0 type vlan ifname bond0.hmn0 dev bond0 id 4 ipv4.method disabled ethernet.mtu 9000 ipv6.method disabled
nmcli connection up bond0.hmn0
```

LAN 0 setup:

```bash
nmcli connection add con-name lan0 type ethernet ifname lan0 ipv4.method disabled ipv6.method disabled
```

CMN setup (when LAN 0 is not available):

```bash
nmcli connection add con-name bond0.cmn0 type vlan ifname bond0.cmn0 dev bond0 id 7 ipv4.method disabled ethernet.mtu 9000 ipv6.method disabled 
nmcli connection up bond0.cmn0
```

# Management VM

`eth1` and `eth2`:

```bash
nmcli connection add con-name eth1 type ethernet ifname eth1 ipv4.address 10.1.1.1/16 ipv4.gateway 10.1.0.1 ethernet.mtu 9000 ipv4.method manual ipv6.method disabled
nmcli connection add con-name eth2 type ethernet ifname eth2 ipv4.address 10.254.1.1/17 ipv4.gateway 10.254.0.1 ethernet.mtu 9000 ipv4.method manual ipv6.method disabled
```

`eth3` (redbull's IPs):

```bash
# When eth3 is lan0
nmcli connection add con-name eth3 type ethernet ifname eth3 ipv4.address 10.100.254.5/24 ipv4.gateway 10.100.254.1 ipv4.dns "16.110.135.51,16.110.135.52" ipv4.method manual ipv6.method disabled

# When eth3 is bond0.cmn0
nmcli connection add con-name eth3 type ethernet ifname eth3 ipv4.address 10.102.9.29/25 ipv4.gateway 10.102.9.1 ipv4.method manual ipv6.method disabled
```