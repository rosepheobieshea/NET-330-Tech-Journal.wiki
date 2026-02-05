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

***Don't forget to save your config!!***