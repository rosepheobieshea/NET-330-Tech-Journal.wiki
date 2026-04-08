BGP is an exterior gateway protocol (EGP) which handles automatic routing between nodes on a WAN. Configuring BGP requires an "Autonomous System" (AS) number, essentially the number for the LAN that the border gateway/router connects to the internet. You must know your own AS number, as well as the numbers for the neighbours you want to connect to. To configure BGP, there are two main steps: 
1. Define AS number for router, and numbers of network peers:
```
router bgp <AS number for router>
neighbor <IP of peer router> remote-as <AS number for peer router>
```
2. Advertise networks within the router's AS
```
router bgp <AS number for router>
network <ip address> mask <subnet mask>
```

<img width="677" height="378" alt="image" src="https://github.com/user-attachments/assets/ff776b1a-be43-4052-b87c-ca9d099a4c70" /> \
For example if we are setting up BGP for Partner Company, we would do the following:
```
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 10.15.6.0 mask 255.255.255.0
```