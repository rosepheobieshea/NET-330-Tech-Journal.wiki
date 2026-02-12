# Setting Hostname
```
enable
conf t
hostname <hostname>
```


# VLAN Configuration
**Show Existing VLANs**
`show vlans`

**Delete VLAN**
`no vlan <vlan_number>`

**Creating vlans**
```
enable 
conf t
vlan <number>
name <name>
exit
```

**Assigning vlans single interface**
```
enable
conf t
interface <interface>
switchport access vlan <vlan>
exit
```

**Bulk assigning vlans to interfaces**
```
enable
conf t
interface range fastEthernet0/1-12 (example)
switchport access vlan 100
exit
```

**Switch a port from Access to Trunk**
```
enable
conf t
interface <interface>
switchport trunk encapsulation dotlq
switchport mode trunk
exit
```
*Note:* `switchport trunk encapsulation dotlq` not used by layer 2 switches

**Setting routing addresses for vlans**
```
enable
conf t
ip routing (enables routing for multi-layer switches)
interface vlan <vlan#> 
ip address <vlan routing address> <subnet mask>
``` 

# RIP Configuration
Add all the networks present on the adjacent routers to the table
```
router rip
network <netowrk_ip>
```

# IP Helper
Scoot DHCP requests/replies across different subnets 
* *Note*: Make sure ip helper is enabled on the *opposite* physical or vlan interface from where the DHCP server is
located. If you don't have any VLANs configured on your device then you can use physical interfaces, otherwise you have to use VLANs. Example: if our DHCP server is located on interface 0/0, only enable ip helper on interface 0/1. Check week 5 lab reflection for more details. 

With physical interfaces:
```
interface <interface>
ip helper-address <dhcp server address>
```
With VLAN interfaces:
```
interface vlan <vlan number>
ip helper-address <dhcp server address>
```

***Don't forget to save your config!!***