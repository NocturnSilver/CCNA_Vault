 
## How it all fits in?

### Basics
1. How do we send and receive information to the right person?
	- IPv4 and IPv6 addresses (and MAC address)
2. IPv4 addresses are running out. Can we alleviate this situation? 
	- short term: subnetting, NAT
	- long term: IPv6
3. Creating static routes for every device gets complicated very fast. Is there a way to automate creating routes?
	- Dynamic Routing - (OSPF, RIP, EIGRP, etc.)

### Redundancies and Backups
1. What if our default gateway goes down? Can we find a way to prevent downtime of our default gateway?
	- We use FHRP (First Hop Redundancy Protocol), this allows us to have a redundant router acting as backup default gateway that will take the shared virtual gateway address as soon as the main router is down.

### Security
1. Can we filter traffic going in and out of layer 3?
	- we can use standard or extended ACLs
2. 

## IPv4 and IPv6 Addresses

### Configuration
- the IPv6 configuration follows from IPv4 configuration, except that instead of typing 'ip' the command is changed to 'ipv6'

### Table of Addresses

|                                               | IPv4       | IPv7    |
| --------------------------------------------- | ---------- | ------- |
| All nodes/hosts<br>(functions like broadcast) | 224.0.0.1  | FF02::1 |
| All Routers                                   | 224.0.0.2  | FF02::2 |
| All OSPF routers                              | 224.0.0.5  | FF02::5 |
| ALL OSPF DR/BDRs                              | 224.0.0.6  | FF02::6 |
| ALL RIP Routers                               | 224.0.0.9  | FF02::9 |
| ALL EIGRP Routers                             | 224.0.0.10 | FF02::A |
## Dynamic Routing Protocols

### What do Dynamic Routing Protocols have in Common?
1. They have a metric 
2. They have an administrative distance
3. They have an order of priority 
### Table Summary

|                                    | EIGRP                                            | OSPF                                                                                  | IS-IS | RIP                          |
| ---------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------- | ----- | ---------------------------- |
| description                        | Enhanced Interior Gateway Protocol               | Open Shortest Path First                                                              |       | Routing Information Protocol |
| metric                             | slowest link + delay of all links                | cost = total cost of outgoing interfaces<br>reference bandwidth / interface bandwidth |       | Number of Hops               |
| Administrative <br>Distance        | 90                                               | 110                                                                                   |       | 120                          |
| versions                           | v0<br>v1 - modern version                        | OSPFv1<br>OSPFv2<br>OSPFv3                                                            |       | RIPv1<br>RIPv2<br>RIPng      |
| Router-ID<br>order or priority<br> |                                                  |                                                                                       |       |                              |
| Messages                           |                                                  | Hello<br>DBD<br>LSR<br>LSU<br>LSAck                                                   |       |                              |
| Broadcast address                  | v1 255.255.255.255<br>v2 224.0.0.9<br>ng FF02::9 | 224.0.05                                                                              |       |                              |
| Timers                             |                                                  | Hello: 10s<br>Dead: 40s                                                               |       |                              |
|                                    |                                                  |                                                                                       |       |                              |
