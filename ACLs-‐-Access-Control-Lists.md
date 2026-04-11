# Overview
* ACLs are akin to firewall rules in IOS and come in two flavors - standard and extended. Standard ACLs work exclusively based on source/destination IP addresses and preform no packet filtering. Extended ACLs are more flexible and filter based on a number of perameters including port and protocol (tcp/udp). 
* It is important to note that both types of ACLs will impart a default deny rule as soon as they are created.
* ACLs are assigned to one interface, usually as close to the network resource that they are protecting as possible, and require you to define whether the ACL will apply to incoming packets (in) or outgoing packets (out) for that interface. 

# Usage with examples
Let us use the following network as an example. \
<img width="638" height="376" alt="image" src="https://github.com/user-attachments/assets/e674c2a6-bdac-41f1-aa03-5a5618a3f661" /> \
## Standard ACLs
First let's pretend that I want to block all devices on the 10.0.2.0/24 network from accessing my server at 10.0.3.2. First I need to go my router and create an ACL:
```IOS
Router(config)#ip access-list standard Block2ndNet
Router(config-std-nacl)#deny 10.0.2.0 0.0.0.255
```
Here, I have named my standard ACL and blocked all hosts on the 10.0.2.0/24 network. However this ACL is blocking everything by default so I need to make a rule to permit all other traffic.
```IOS
Router(config-std-nacl)#permit 10.0.1.0 0.0.0.255
```
Now I need to apply this to the right interface on my router. Since this ACL is designed to manage access to my serve I'm going to put it on the interface that it connects to. This ACL will be handling packets coming into the 10.0.3.0/24 network interface, so I'll set my direction to "in".
```IOS
Router(config)#interface gigabitEthernet 0/0
Router(config-if)#ip access-group Block2ndNet in
```

## Extended ACLs
Now let's pretend I'm okay with both network segments accessing the server, but I only want to allow 10.0.2.0/24 hosts to communicate with the webserver. In this situation I would filter by port.
```
Router(config)#ip access-list extended AllowHTTP2ndNet
Router(config-ext-nacl)#permit ip any 10.0.1.0 0.0.0.255
Router(config-ext-nacl)#permit tcp any host 10.0.3.2 eq 80
Router(config)#interface gigabitEthernet 0/0
Router(config-if)#ip access-group AllowHTTP2ndNet in
```


