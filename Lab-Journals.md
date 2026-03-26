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

# Week 7 - Issues and Troubleshooting
I unfortunately could not figure out how to get my network working. The layer 3 switches in particular were giving me trouble. At first I couldn't figure out how to assign IP addresses to their backbone interfaces so they could talk to the router - then I remembered that I have to assign the IP address to the VLAN interface, and then set the physical interface to access that VLAN. \
Once I got past that issue I am still unable to figure out how to get my end devices to communicate with any other parts of the network. My first instinct was to set up an IP route from the Edge networks to the backbone network, but that didn't work. My next instinct was to try to use PAT, but because it's a layer 3 switch I don't have any NAT capability. \
I've consulted a few classmates, but they were having similar issues to myself and were ultimately unable to help. My tech journal and researching online also revealed few useful results. At this point I'm stuck.

# Week 9 - Lab 9.2 Issues
I was able to successfully set up BGP on all the routers apart from the Burlington-BTV router. I am able to communicate freely on all parts of the network that do not involve the Burlington network. I have followed all the lab instructions to the best of my knowledge, however I am still not able to get it working. From the other network segments I can ping the Burlington-BTV router's WAN interface at 192.168.2.2, but not any of the internal interfaces or hosts on the 172.16.0.0 or 172.16.10.0 networks. To me this indicates some internal routing issues within the router, however I am not sure how to solve this. \
It turned out that on the Vermont ISP router I did not advertise Foster CO as a neighbor which was causing all my issues. Bleh.