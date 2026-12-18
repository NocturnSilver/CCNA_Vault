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
| 7   | Show the secret hash                                                                                                                | R# show running-config \| include secret<br><br>                                                                    |
| 8   | Save the running config to the startup config                                                                                       | R# write memory                                                                                                     |


## 2. VLANs, Layer-2, EtherChannel
1. [ ] In Office A, configure a layer-2 EtherChannel named PortChannel1 between DSW-A1 and DSW-A2 using a Cisco-Proprietary protocol. Both switches should actively try to form an EtherChannel
2. [ ] In office B, configure a layer-2 EtherChannel named PortChannel1 between DSW-B1 and DSW-B2 using an open standard protocol. Both switches should actively try to form an EtherChannel.
3. [ ] Configure all links between Access and Distribution switches, including the EtherChannels, as trunk links.
	- [ ] Explicitly disable DTP on all ports
	- [ ] Set each trunk's native VLAN to VLAN 1000 (unused-not vulnerable to VLAN hopping attacks).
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

| Num | Reason                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Command                                                                                                                                                                                                                                                                                                                                                                                         |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | In Office A, configure a layer-2 EtherChannel named PortChannel1 between DSW-A1 and DSW-A2 using a Cisco-Proprietary protocol. Both switches should actively try to form an EtherChannel<br><br>find the connecting interfaces using cdp <br><br>Check the Etherchannel summary. (s - layer 2, U - in use)                                                                                                                                                                                    | R(config-if-range)# channel-group 1 mode desirable<br><br><br><br>R# show cdp neighbors<br><br>R# show etherchannel summary<br><br>R# write memory                                                                                                                                                                                                                                              |
| 2   | In office B, configure a layer-2 EtherChannel named PortChannel1 between DSW-B1 and DSW-B2 using an open standard protocol. Both switches should actively try to form an EtherChannel.<br><br>find the connecting interfaces using cdp <br><br>Check the Etherchannel summary. (s - layer 2, U - in use)<br><br>Notes:<br>1. both devices must have the same speed, etherchannel protocol, etc.                                                                                               | R(config)#channel-group 1 mode active <br><br><br><br><br>R# show cdp neighbors<br><br>R# show etherchannel summary<br><br>R# write memory                                                                                                                                                                                                                                                      |
| 3   | Configure all links between Access and Distribution switches, including the EtherChannels, as trunk links.<br>- Explicitly disable DTP on all ports<br>- Set each trunk's native VLAN to VLAN 1000 (unused).<br>-  In office A, allow VLANs 10, 20, 40, and 99 on all trunks<br>- In office B, allow VLANs 10, 20, 30, and 99 on all trunks<br><br>Notes:<br>1.  you must also configure the etherchannel for the allowed VLANs                                                               | R# show cdp neighbor<br><br>R(config-if-range)# switchport mode trunk<br><br>R(config)# int po1<br>R(config-if)# switchport mode trunk<br><br>R(config-if-range)# switchport nonegotiate <br><br>R(config)#switchport trunk native vlan 1000<br><br>R(config-if)#switchport trunk allowed vlan 10,20,40,99<br><br>R(config-if)#switchport trunk allowed vlan 10,20,30,99<br><br>R# write memory |
| 4   | Configure one of each office's Distribution switches as a VTPv2 server. Use domain name JeremysITLab.<br>- verify that other switches join the domain<br>- Configure all Access switches as VTP clients.<br><br>Notes:<br>1. show vtp status allows us to confirm default state, mode, and version<br>2. Check another switch to see if they joined the VTP domain using the vtp status command.                                                                                              | R# show vtp status<br><br>R(config)# vtp mode server<br><br>R(config)# vtp domain JeremysITlab<br><br>R(config)# vtp version 2<br><br>R(config)# vtp mode client<br><br>R# write memory                                                                                                                                                                                                         |
| 5   | In office A, create and name the following VLANs on one of the Disribution switches. Ensure that VTP propagates the changes.<br>- VLAN 10: PCs<br>- VLAN 20: Phones<br>- VLAN 40: Wi-FI<br>- VLAN 99: Management<br><br>Notes:<br>1. Check the VTP propagates changes using show vlan brief                                                                                                                                                                                                   | R(config)#vlan 10<br>R(config-vlan)# name PCs<br>R(configvlan)#vlan 20<br>R(config-vlan)# name Phones<br>R(configvlan)#vlan 40<br>R(config-vlan)# name Wi-Fi<br>R(configvlan)#vlan 99<br>R(config-vlan)# name Management<br><br>R# show vlan brief<br><br>R# write memory                                                                                                                       |
| 6   | In office B, create and name the following VLANs on one of the Disribution switches. Ensure that VTP propagates the changes.<br>- VLAN 10: PCs<br>- VLAN 20: Phones<br>- VLAN 30: Servers<br>- VLAN 99: Management                                                                                                                                                                                                                                                                            | R(config)#vlan 10<br>R(config-vlan)# name PCs<br>R(configvlan)#vlan 20<br>R(config-vlan)# name Phones<br>R(configvlan)#vlan 30<br>R(config-vlan)# name Servers<br>R(configvlan)#vlan 99<br>R(config-vlan)# name Management<br><br>R# write memory                                                                                                                                               |
| 7   | Configure each Access switch's access port<br>- LWAPs will not use FlexConnect<br>- PCs in VLAN 10, Phones in VLAN 20<br>- SRV1 in VLAN 30<br>- Manually configure access mode and explicitly disable DTP<br><br>Notes:<br>1. Not using Flexconnect means that all traffic will be tunnelled to WLC1 in the management VLAN. This means office B doesn't need it's own Wi-Fi VLAN<br>2. Connection to WLAPs can be access ports, because they only need to have access to the management VLAN | R(config-if)#switchport nonegotiate<br><br>R(config-if)# switchport mode access<br><br>R(config-if)#switchport access vlan 99<br><br>R(config-if)#switchport access vlan 10<br><br>R(config-if)#switchport voice vlan 20<br><br>R(config-if)#switchport access vlan 30<br><br>R# write memory                                                                                                   |
| 8   | Confgure ASW-A1's connection to WLC1:<br>-It must support the Wi-Fi and managment VLANs.<br>- The mangement VLAN shuold be untagged<br>- Disable DTP                                                                                                                                                                                                                                                                                                                                          | R(config-if)#switchport mode trunk<br><br>R(config-if)# switchport trunk allowed vlan 40,99<br><br>R(config-if)# switchport trunk native vlan 99<br><br>R(config-if)# switchport nonegotiate<br><br>R# write memory                                                                                                                                                                             |
| 9   | Administratively disable all unused ports on Access and Distributions switches<br><br>Notes:<br>1. All status that shows not connected must be shutdown administratively                                                                                                                                                                                                                                                                                                                      | R(config-if-range)# shutdown<br><br>R#show interfaces status<br><br>R# write memory                                                                                                                                                                                                                                                                                                             |

## 3. IP address, Layer-3 EtherChannel, HSRP

1. Configure the following IP addresses on R1's interfaces and enable them:
2. Enable IPv4 routing on all core and Dsitribution switches
3. Create a Layer-3 EtherChannel between CSW1 and CSW2 using a Cisco-proprietary protocol. Both switches should actively try to form an EtherChannel. Configure the following
4. Configure the following IP addresses on CSW1. Disable all unused interfaces.
