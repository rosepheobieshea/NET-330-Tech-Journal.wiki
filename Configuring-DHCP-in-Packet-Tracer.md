# Dealing with Packet Tracer DHCP Config
<img width="930.75" height="582" alt="image" src="https://github.com/user-attachments/assets/de93808b-87c3-4d77-afda-f3b8bd5e4633" /> \
In my opinion the Packet Tracer DHCP graphical configuration tool is particularly garbage and has some weird usability quirks. Look out for the following things:
* serverPool: this is the default DHCP pool that cannot be deleted. It is best to modify this to fit the needs of a non-essential network such as management. 
* Pool length calculation: unlike normal DHCP configuration tools, you cannot simply specify and end address for your DHCP pool (eg. 10.0.3.20  - 10.0.3.200). Instead you must input the start IP address and then specify the end address by calculating the maximum number of users. For example if I wanted to start my pool at 10.0.3.20 and end it at 10.0.3.200 I would have to subtract 200-20 and input 180 into the maximum users field. 

# Assigning IP helper addresses to VLANs
Just like with flat networking you need to enable IP helper to pass DHCP requests across subnets.
```
enable
conf t
interface vlan <vlan number>
ip helper-address <DHCP Server IP Address>
```
This will tell a certain VLAN where to pass DHCP requests to.