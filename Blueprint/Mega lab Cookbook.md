## Things to Remember
1. Save the device configuration (running to startup config)
2. 

## Network Topology 
1. 3-Tier LAN
	1. Core and Distribution switches - Catalyst 3650 Switches (supports type 9)

## 1. Initial Setup 
1. [ ] Configure the appropriate hostname on each router/switch
2. [ ] Configure the enable secret (jeremysitlab) on each router/switch Use type 9 hashing if available; otherwise use type 5.
3. [ ] Configure the user account (cisco) with secret (ccna) on each router/switch. Use type 9 hashing if available, otherwise use type 5.
4. [ ] Configure the console line to require login with a local user account. 
5. [ ] Set a (30-minute) inactivity timeout.
6. [ ] Enable synchronous logging
- NSA recommends type 8 hashing for cisco 2013 and above. [source](https://media.defense.gov/2022/Feb/17/2002940795/-1/-1/1/CSI_CISCO_PASSWORD_TYPES_BEST_PRACTICES_20220217.PDF)

| Num | Reason                                                                                                                              | Command                                                                                                             |
| --- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 1   | Configure the appropriate hostname on each router/switch                                                                            | R(config)# hostname \<name>                                                                                         |
| 2   | Configure the enable secret (jeremysitlab) on each router/switch Use type 9 hashing if available; otherwise use type 5.             | R(config)# enable secret<br><br>R(config)# enable algorithm-type scrypt secret \<secret>                            |
| 3   | Configure the user account (cisco) with secret (ccna) on each router/switch. Use type 9 hashing if available, otherwise use type 5. | R(config) username \<user> secret \<pass><br><br>R(config)# username \<user> algorithm-type scrypt secret \<secret> |
| 4   | Configure the console line to require login with a local user account.                                                              | R(config)# line console 0<br><br>R(config-line)# login local                                                        |
| 5   | Set a (30-minute) inactivity timeout.                                                                                               | R(config-line)# exec-timeout \<mins>                                                                                |
| 6   | Enable synchronous logging                                                                                                          | R(config-line)# logging synchronous                                                                                 |
| 7   | Show the secret hash                                                                                                                | R# show running-config \| include secret                                                                            |


## 2. VLANs, Layer-2, EtherChannel
1. [ ] In Office A, configure a layer-2 EtherChannel named PortChannel1 between DSW-A1 and DSW-A2 using a Cisco-Proprietary protocol. Both switches should actively try to form an EtherChannel
2. [ ] In office B, configure a layer-2 EtherChannel named PortChannel1 between DSW-B1 and DSW-B2 using an open standard protocol. Both switches should actively try to form an EtherChannel.
3. [ ] Configure all links between Access and Distribution switches, including the EtherChannels, as trunk links.
	- [ ] Explicitly disable DTP on all ports
	- [ ] Set each trunk's native VLAN to VLAN 1000 (unused).
	- [ ] In office A, allow VLANs 10, 20, 40, and 99 on all trunks
	- [ ] In office B, allow VLANs 10, 20, 30, and 99 on all trunks
4. Configure one of reach office's Distribution switches as a VTPv2 server. Use domain name JeremysITLab.
	- [ ] Verify that other switches join the domain
	- [ ] Configure all Access switches as VTP clients.
5. [ ] In office A, create and name the following VLANs on one of the Disribution switches. Ensure that VTP propagates the changes.
	- [ ] VLAN 10: PCs
	- [ ] VLAN 20: Phones
	- [ ] VLAN 40: Wi-FI
	- [ ] VLAN 99: Management
6. [ ] In office B, create and name the following VLANs on one of the Disribution switches. Ensure that VTP propagates the changes.
	- [ ] VLAN 10: PCs
	- [ ] VLAN 20: Phones
	- [ ] VLAN 40: Wi-FI
	- [ ] VLAN 99: Management
7. [ ] Configure each Access switch's access port
	- [ ] LWAPs will not use FlexConnect
	- [ ] PCs in VLAN 10, Phones in VLAN 20
	- [ ] SRV1 in VLAN 30
	- [ ] Manually configure access mode and explicitly disable DTP
8. [ ] Confgure ASW-A1's connection to WLC1:
	- [ ] It must support the Wi-Fi and managment VLANs.
	- [ ] The mangement VLAN shuold be untagged
	- [ ] Disable DTP
9. Administratively disable all unused ports on Access and Distributions switches

| Num | Reason                                                                                                                                                                                                           | Command                                                                                                             |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 1   | In Office A, configure a layer-2 EtherChannel named PortChannel1 between DSW-A1 and DSW-A2 using a Cisco-Proprietary protocol. Both switches should actively try to form an EtherChannel                         | R(config)#                                                                                                          |
| 2   | In office B, configure a layer-2 EtherChannel named PortChannel1 between DSW-B1 and DSW-B2 using an open standard protocol. Both switches should actively try to form an EtherChannel.                           | R(config)# <br><br>R(config)#                                                                                       |
| 3   | Configure all links between Access and Distribution switches, including the EtherChannels, as trunk links.                                                                                                       | R(config) username \<user> secret \<pass><br><br>R(config)# username \<user> algorithm-type scrypt secret \<secret> |
| 4   | Configure one of reach office's Distribution switches as a VTPv2 server. Use domain name JeremysITLab.                                                                                                           | R(config)# line console 0<br><br>R(config-line)# login local                                                        |
| 5   | In office A, create and name the following VLANs on one of the Disribution switches. Ensure that VTP propagates the changes.<br>- VLAN 10: PCs<br>- VLAN 20: Phones<br>- VLAN 40: Wi-FI<br>- VLAN 99: Management | R(config-line)# exec-timeout \<mins>                                                                                |
| 6   | In office B, create and name the following VLANs on one of the Disribution switches. Ensure that VTP propagates the changes.<br>- VLAN 10: PCs<br>- VLAN 20: Phones<br>- VLAN 30: Wi-FI<br>- VLAN 99: Management | R(config-line)# logging synchronous                                                                                 |
| 7   | Configure each Access switch's access port                                                                                                                                                                       | R# show running-config \| include secret                                                                            |
| 8   | Confgure ASW-A1's connection to WLC1:                                                                                                                                                                            |                                                                                                                     |
| 9   | Administratively disable all unused ports on Access and Distributions switches                                                                                                                                   |                                                                                                                     |
