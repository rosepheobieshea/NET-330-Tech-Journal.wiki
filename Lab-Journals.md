# Week 4
This lab wasn't too bad. I messed myself up a bit with trying to connect one switch to another, and then to the router which messed things up. It was also a bit difficult to get RIP working initially because I didn't have all the VLANs configured on each interface. Once I solved these issues things went pretty smoothly.

# Week 5
Oh my god pay attention to edge vs. core so you dont have to reconfigure all of your core switches again! Other than that *minor* hiccup everything went pretty smoothly. The only real trouble was configuring IP helper. As per the last lab where we dealt with IP helper, you assign the helper to a specific interface. However that didn't work in this case either because I was using a layer 3 switch rather than a dedicated router, or that I had vlans configured this time. The work around was pretty easy though - I just assigned my helper address to the my VLAN interfaces, rather than the physical ones. Ended up looking like this: 
```
vlan 1: no ip helper since this is where the dhcp server lives 
vlan 100: ip helper-address 10.2.6.2 (address of dhcp server) 
vlan 200: ip helper-address 10.2.6.2 
and so on and so forth 
```
After getting past that trouble though, everything went super smoothly.