# Static Routing
Take the following image as an example: \
<img width="465" height="256" alt="{11A6227D-185F-40DA-84F3-5E13D426E1F0}" src="https://github.com/user-attachments/assets/4d97f820-0cdb-454c-9e47-9ac4ce06ed1d" /> \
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