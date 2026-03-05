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

