# Static Routing
Take the following image as an example: \
<img width="465" height="256" alt="{11A6227D-185F-40DA-84F3-5E13D426E1F0}" src="https://github.com/user-attachments/assets/4d97f820-0cdb-454c-9e47-9ac4ce06ed1d" /> \
<img width="802" height="819" alt="{E87F8C35-2BDD-4B85-B4ED-AB860CDFA461}" src="https://github.com/user-attachments/assets/31fe6939-a821-42d5-b554-784b94eb4dce" /> \
We need to connect the two routers together and then make each of the routers aware of the other networks on their neighboring routers. \
Let's configure Router 1 (R1) first:
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
```
In this block we first assigned addresses to our two interfaces, the ethernet for the server and the serial connection for the other router. Then, we told the router it could connect to the 30.0.0.0 network through the 20.0.0.0 with our `ip route` command. 

Now let's configure router 0 (R0):
```
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2
```
The configuration is much the same as R1, except we have changed the IP addresses for the different networks. We are also advertising the server network of 10.0.0.0 as 50.0.0.0 for R0. We are doing this because we are going to set up Network Address Translation on R1.

# Static NAT
First we need to define an "inside" and "outside" for our interfaces. Normally, you can think of the inside as the private network and the outside as the public network. 
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
Now that we have defined our inside and outside designations, we can configure our static NAT rule:
```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```
Notice that "inside" is used to designate that our 10.0.0.2 address originates from eth0 and should be translated to the address 50.0.0.1 to the outside interface serial0. 

# Static PAT
<img width="518" height="312" alt="{49E145A5-06E5-48CF-A807-F0C59483F97C}" src="https://github.com/user-attachments/assets/1ed52c12-34c5-4f3c-b204-26c93a12af87" /> \
Lets assume we have already set our ethernet and serial interfaces to the appropriate addresses based off the above image. Define outside and inside interfaces, in this case eth0 will be our inside and serial0 will be our outside. \
Now we will create a pool of public or outside addresses which our private or inside hosts on the 192.168.0.0 network can use. In this case the pool only has one address:
```
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```
We now to create an access list to define which clients are allowed to use the pool we just created:
```
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```
Notice we specified 192.168.0.0, this means that any client within that subnet is allowed to use the pool we just created.
We now need to bind the access list and rule together and associate it with either the outside or inside interface. 
```
R1(config)#ip nat inside source list 1 pool test overload
```
With this command we are specifying that clients on the inside network from access list 1 can use the NAT pool "test". "Overload" specifies how many clients can use the IP address, in this case 64,000.

# Bringing it all together
<img width="1104" height="745" alt="{EBF8F90B-3234-4300-A096-03E33140FF08}" src="https://github.com/user-attachments/assets/59d7bb7d-768a-430e-a435-f53a5193de7d" /> \
## Configuring PAT
Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server:
* Remember: Foster and Skiff are using private IP addresses (192.168....) - so they can use a shared public IP to access Internet services (such as the Burlington Telecom Server)
* Must demonstrate that NAT is working by showing ip nat translation table.  You will need to ping the server from CC pc's to generate entries in the table
* Hint: access lists can have more than one network in them - just enter a "access-list 1 permit..." line for each network that is allowed (Skiff and Foster)
* Remember: make sure to use an IP from the Champlain Public Network as the PAT pool address

**Static Route** \
First we need to direct all traffic coming through the router out to the IP address of the BT Telecom router, essentially our default gateway:
`ip route 0.0.0.0 0.0.0.0 219.93.144.2`
Notice that the first `0.0.0.0` is the ip address and the second one is the subnet mask.

**Inside/Outside NAT** \
We now need to define which inteface is the outside and which one is the inside:
```
interface fa0/0
ip nat inside
interface fa0/1
ip nat outside
```
Remember that fa0/0 is facing the CC backbone network, while fa0/1 is facing the BT telecom network.

**CC Router Access list** \
Now we need to decide which subnets will be allowed to use the public IP address via PAT. Note the wildcard subnet mask, this stipulates which octets in the IP address may change and by how much. 
```
access-list 1 permit 192.168.1.0 0.0.0.255 (Foster network)
access-list 1 permit 192.168.3.0 0.0.0.255 (Skiff network)
```

**CC Router PAT** \
We specify the public IP address pool to be used, in this case only one address, and the subnet mask. Next, we tie the access list we just created to the IP pool.
```
ip nat pool champ_pool 219.93.144.120 219.93.144.120 netmask 255.255.255.0
ip nat inside source list 1 pool champ_pool overload
```

**Checking** \
Send a few pings from your host devices to the server to generate some entries and then run `sh ip nat trans` to see the active entries. 

## Configuring Static NAT Route
We want to be able to access the Ireland Datacenter public web server from the Burlington Server. The webserver has the address 192.168.7.2 and needs to be accessed by the 219.93.144.0 network. On the CC Border Router enter: \
`ip nat inside source static 192.168.7.2 219.93.144.3` \
The first IP address is of course the address of the web server, and the second address is what that server will be aliased as for the BT Telecom network. 