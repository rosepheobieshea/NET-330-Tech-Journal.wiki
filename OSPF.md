
# Configuration
To configure OSPF you must first have all your interfaces assigned with their appropriate IP addresses. You will need to enter all networks that are directly attached to the router. You will need to configure this for all routers in a given area.
```
router ospf <instance number>
```
You can set the instance number to anything you want and you can assign multiple networks to one instance.
```
network <network address> <wildcard subnet mask> area 0
```
It is very important that you set the advertisement area to 0 as this designates the router you are currently on.

# Authentication 
There are two types of OSPF authentication availible for IOS, plaintext and MD5 cryptographic hashing. Never use plaintext. \
Authenitication can be preformed on a per-interface basis like so:
```
interface <interface>
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 <password>
```

It may be also assigned per ospf area:
```
router ospf 1
area 0 authentication message-digest
```

## Example
<img width="703" height="568" alt="{E9DB54AB-55AF-474E-A047-EA402DC627F0}" src="https://github.com/user-attachments/assets/9f73469a-2500-445d-a1ee-886f9dc00f89" /> \
Take this diagram for example. I want to set up OSPF for my East Router. I connect to the other routers on the backbone with the address 10.10.1.21/30 and to the East edge network with the address 10.10.20.1/24. Therefor I will need to advertise both networks on my router.
```
router ospf 1
network 10.10.1.0 0.0.0.255 area 0
network 10.10.20.0 0.0.0.255 area 0
```

Now that I have the East router setup I want to connect up my data center router. It has the addresses 10.10.1.22/30 and 10.10.1.34/30.
```
router ospf 1
network 10.10.1.0 0.0.0.255 area 0
```
Notice that even though the two networks are in different subnets, because of my wildcard subnet mask my ospf rule will accept both subnets with one network entry.

# OSPF Notes
Routing - sending information among other places on the network \
Forwarding - sending packets across interfaces within a router

## IP Route Lookup
Based on destination address \
Longest match - more specific prefix preferred over more general one

## IP Forwarding
Router decides which interface a packet leaves \
Forwarding decisions:
* Dest. address
* Class of service
* Local requirements (e.g. packet filtering)

## RIBs and FIBs
FIB - Forwarding table 
* contains destinations and interfaces for those destinations
* used by router internally

RIB - Routing Table
* Contains list of all possible next hops 
* Contains list of multiple destinations and all hops necessary to get there

## IGP
Internal gateway protocol - can be any number of protocols like:
* RIP
* OSPF 
* IS-IS

## EGP
Exterior gateway protocol - used on the WAN, WWW, Internet whatever you want to call it to manage routes. High scalability, reliable \
Policy
* Contains agreements between ISPs
* Merge separate organizations
