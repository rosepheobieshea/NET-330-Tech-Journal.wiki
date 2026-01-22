**Creating vlans**
```
enable 
conf t
vlan <number>
name <name>
exit
```
wow you made a vlan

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