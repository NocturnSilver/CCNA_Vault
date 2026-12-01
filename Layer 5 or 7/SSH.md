	#layer5

## Troubleshooting
- when you set a password using login but decided to configure the console line to require users to login using one of the configured usernames on the device - you wont be able to login using the old password because the mode will change from login to login local

## Context
- management IP address - an IP address assigned to the switch so administrators can remotely access, monitor, and configure it over the network.
	- switches forward ethernet frames without an IP address, so a management IP is only needed for administrative access rather than passing regular user data.

## Console Port Security - Login
- by default no password is needed to access the CLI of a Cisco IOS device via the console port.
- you can configure a password on the console line
	- a user will have to enter a password to access the CLI via the console port

### security - login commands
- We can configure a password on the console line. A user will have to enter a password to access the CLI via the console port. This means that when you plug the through the console port it will directly ask for the password after you press any key

| Number | Reason                                                                                               | Commands                             |
| ------ | ---------------------------------------------------------------------------------------------------- | ------------------------------------ |
| 1      | Enter line configuration mode. There is only a single console line, so the number is always 0        | R(config)# line console 0            |
| 2      | Configure a password that                                                                            | R(config-line)# password \<password> |
| 3      | enable password checking                                                                             | R(config-line)# login                |


### local login commands
- you can configure the console line to require users to login using one of the configured usernames on the device. This means at the login from console it will demand a password directly after you press any key at the start

| Number | Reason                                                                                        | Commands                                     |
| ------ | --------------------------------------------------------------------------------------------- | -------------------------------------------- |
| 1      | Enter line configuration mode. There is only a single console line, so the number is always 0 | R(config)# username \<user> secret \<secret> |
| 2      | Tell device to require user to login using one of the configured usernames on the device      | R(config-line)# login local                  |
|        |                                                                                               |                                              |

### Other commands
| Number | Reason                                                        | Commands                          |
| ------ | ------------------------------------------------------------- | --------------------------------- |
| 1      | log the user out after 3 minutes and 30 seconds of inactivity | R(config-line)# exec-timeout 3 30 |
| 2      |                                                               |                                   |
|        |                                                               |                                   |
## Layer 2 Switch - Management IP
 - You can assign an IP address to an SVI to allow remote connections to the CLI of the switch (using Telnet or SSH)
- layer 2 do not perform packet routing - they aren't IP routing aware

### Configuration Layer 2 Switch Management IP
| Number | Reason                                                                                                                                                                                                                                                                                                                                                      | Commands                                                                                                                       |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1      | Enters interface configuration. Many switches assign the management IP to a logical management interface or switch virtual interface (SVI) often on VLAN 1 by default or dedicated management VLAN<br><br>then configure the ip address on the SVI in the same way as on a multilayer switch. Enable the interface if necessary<br><br>Enable the interface | SW(config-if)# interface  vlan\[num]<br><br>SW(config-if)# ip address \<ip_addr\> \<netmsk\><br><br>SW(config-if)# no shutdown |
| 2      | Configure the switch's default gateway.                                                                                                                                                                                                                                                                                                                     | SW(config)#ip default-gateway 192.168.1.254                                                                                    |

## Telnet
- protocol used to remotely access the CLI of a remote host. Developed in 1969
- largely replaced by SSH, which is more secure.
	- Telnet sends data in plain text. No encryption
	- li