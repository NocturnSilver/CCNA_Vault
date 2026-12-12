#layer3
# Goals
- 4.1 Configure and verify inside source NAT using static and pools
# Recall
- Private IPv4 Addresses
- Static NAT and configs
# Summary
- problem: There isn't enough IPv4 Addresses
- short term solution: CIDR, Private IPv4 Addresses, and NAT
- long term solution: IPv6

# Troubleshooting
- When configuring the one-to-one IP address the inside-global-ip must be assigned to you (owned by you). You can't just use any public IP address
- the outside local and outside global will be the same if the destination NAT is not configured (CCNA does not include destination NAT)
- when a source has already been translated using ip nat inside source static, if another source is translated to the same destination, it will be ignored and only the first entry will be translated to the destination address.

## Private IP4 Addresses (RFC 1918)
- IPv4 doesn't provide enough addresses for all devices that need an IP address in the modern world
- The long term solution is to switch to IPv6
- There are three main short-term solutions:
	- CIDR, Private IPv4 Addresses, and NAT
- RFC 1918 specifies the following IPv4 address ranges as private. You are free to use these addresses in your networks. They don't have to be globally unique.
	- 10.0.0.0/8 (10.0.0.0 to 10.255.255.255) - class A
	- 172.16.0.0/12 (172.16.0.0 to 172.31.255.255) - class B
	- 192.168.0.0/16 (192.168.0.0 to 192.168.255.255) - class C
- Private IP addresses cannot be used over the internet
	- 1. duplicate addresses
	- 2. Private IP addresses can't be used over the internet, so the PCs can't access the internet

## NAT (network address translation)
- used to modify the source and/or destination IP addresses of packets
- There are various reasons to use NAT, but the most common reason is to allow hosts with private IP addresses to communicate with other hosts over the internet.

### NAT Basic Mechanics
- Router translates the source from a host but keeps destination same before sending to server. 
	- (src: 192.168.0.167, dst: 8.8.8.8) -> (src: 203.0.113.1, dst: 8.8.8.8)
- router sends the packet with the translated destination to the server. 
	- (203.0.113.1, dst: 8.8.8.8)
- server sends response back to the router using translated
	- (src: 8.8.8.8, dst: 203.0.113.1)
- the router translates the destination address into the original source address of the client 
	- (src: 8.8.8.8, dst: 203.0.113.1) -> (src: 8.8.8.8, dst: 192.168.0.167)

## Static NAT
- problem: Using private IPv4 addresses, how to we communicate over the internet if our addresses are no longer unique?
- solution: NAT translates a private IPv4 address into a unique global address that can be used in the internet.
- further problem: It requires a one-to-one mapping so it doesn't help preserve IP addresses
- further solution: NAT overloading (AKA PAT)

### Purpose of Static NAT
- translates a single inside local address to a single inside global address or a single outside local address to a single outside global address
- involves statically configuring one-to-one mappings of private IP addresses to public IP addresses.
### Context
- inside/outside - location of the host
- local/global - perspective
- vicinity - an area divided by a router or a device that performs NAT
- inside - in this context means 'from the perspective of the private network'
- outside - in this context means 'from the perspective of the global network'
- local - the addresses in the vicinity using the current perspective
- global - the addresses outside the vicinity using the current perspecive
- an inside local IP address is mapped to an inside global IP address.
### Mechanics
- inside local IP address is mapped to an inside global IP address
	- inside local - The IP address of the inside host, from the perspective of the local network
		- or (The Private IP address of the client without translation)
	- inside global - The IP address of the inside host, form the perspective of the outside host 
		- or (the Public IP address of the client after NAT) 
		- the public IP that represents your internal device out on the external network
	- outside local - the IP address of the outside host, from the perspective of the local network.
		- or (The server address )
		- The IP of the external host as seen by the device on your inside network. This is the same as outside global most of the time unless you are translating outside destinations.
	- outside global - The IP address of the outside host, from the perspective of the outside network.
		- the actual public IP of the external host or server you're reaching

### Static NAT configuration

| Number | Reason                                                                                                                                                                                                                                      | Command                                                                      |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 1      | Define the inside interface(s) connected to the internal network (go to interface config mode fi                                                                                                                                            | R(config-if)# ip nat inside                                                  |
| 2      | Define the inside interface(s) connected to the external network (go to interface config mode                                                                                                                                               | R(config-if)# ip nat outisde                                                 |
| 3      | Confgure one to one IP address mappings. Inside local is the private ipv4 address and inside global is the global ip                                                                                                                        | R(config)#ip nat inside source static \<inside-local-ip> \<inside-global-ip> |
| 4      | display all th                                                                                                                                                                                                                              | R# show ip nat translations                                                  |
| 5      | Manually clear all dynamic                                                                                                                                                                                                                  | R# clear ip nat translation *                                               Shows the following:<br>1. total active translations - shows static, dynamic and extended translations<br>2. peak translations - highest number of translations that have been in the router's table<br>3. outside and inside interfaces. <br>3.  peaked  | R# show ip nat statistics                                                    |

## Dynamic NAT
- translates local addresses to global addresses that are all allocated from a pool.
## NAT Overloading or PAT
- Uses ports to translate inside local address to one or more inside global addresses. NAT router uses port numbers to keep track of which packets belong to each host.
- NAT overloading is also called Port Address Translation (PAT)

## NAT Overlapping
- use it when the addresses on an internal network conflict with the addresses on another network
- The internal addresses must be translated to unique addresses on the external network
- Addresses on the external network must be translated to unique addresses on the internal network
- translation can be performed by either static dynamic N

## Commands

| number | reasons                                                                 | commands                                                                              |
| ------ | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1      | Configure a static inside local to inside global IP address translation | ip nat inside source static \[inside-local] \[inside-global]                          |
| 2      | Configure outside local to outside global                               | ip nat outside source static \[outside global] \[outside-local]                       |
| 3      | Creates a NAT pool                                                      | ip nat pool \[nat-pool] \[start-ip] \[end-ip] {netmaask mask \| prefix-length prefix} |
| 4      | Enable Translation of inside local addresses                            | ip nat inside source list [access-list] pool [nat-pool] \[overload]                   |
| 5      | Configure NAT overload or PAT with a single inside global address       | ip nat inside source list [access-list] interface [outside-interface] overload        |
| 6      | Configure NAT overload with a NAT pool                                  | ip nat inside source list [access-list] pool [nat-pool] overload                      |