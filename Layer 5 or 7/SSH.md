	#layer5

## Troubleshooting
- when you set a password using login but decided to configure the console line to require users to login using one of the configured usernames on the device - you wont be able to login using the old password because the mode will change from login to login local
- if an enable password/secret isn't configured, you won't be able to access privileged exec mode when connecting via telnet.
- Old versions of the IOS only have 5 VTY lines. Even if you configure all 16 lines, they display separately in the config
- You cannot use login for ssh, only login local

## Context
- management IP address - an IP address assigned to the switch so administrators can remotely access, monitor, and configure it over the network.
	- switches forward ethernet frames without an IP address, so a management IP is only needed for administrative access rather than passing regular user data.
- Telnet/SSH is configured on the VTY lines. There are 16 lines available, so up to 16 users can be connected at once. (VTY stands for Virtual Tele Type)
- Line console - enter the line configuration mode for a device's physical console port
- line vty - enters configuration mode for the virtual terminal lines. It handles remote command-line access

## Summary
- In order to manage a switch you need to give it a management IP address
- For setting up telnet and SSH we would want to setup enable secret and username 
- 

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
| 1      | set a username and password that can be used for login local                                  | R(config)# username \<user> secret \<secret> |
| 2      | Enter line configuration mode. There is only a single console line, so the number is always 0 |                                              |
| 3      | Tell device to require user to login using one of the configured usernames on the device      | R(config-line)# login local                  |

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
	- Telnet server listens for telnet traffic on TCP port 23
- connect: telnet ip-address

### Telnet Config
| Number | Reason                                                                                                                                                                    | Commands                                                                                 |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1      | If an enable pasword/secret isn't configured, you won't be able to access privileged exec mode when connecting via telnet<br><br>set a username and password to overwrite | R(config)# enable secret \<secret><br><br>R(config)# username \<user> secret \<password> |
| 2      | Configure an ACL to limit which devices can connect to the VTY lines                                                                                                      | R(config-line)# login local                                                              |
| 3      | Configure the VTY lines (16 max lines) so up to 16 users can be connected at once. Start (0-15); End (0-15)                                                               | R(config)# line vty \<start> \<end>                                                      |
| 4      | Allow enable/disable connections from certain protocols such as telnet and ssh                                                                                            | R(config-line)# transport input \<telnet \| ssh \| telnet ssh  \| all  \| none >         |
| 5      | Apply the ACL to the VTY lines                                                                                                                                            | R(config-line)# access-class <acl_name \| acl_num> <in \| out >                          |
|        |                                                                                                                                                                           |                                                                                          |

## SSH (Secure Shell)
- developed in 1995 to replace less secure protocols Telnet.
- SSHv2 is a major revision of SSHv1 and was released in 2006
- if a device supports both version 1 and version 2 , it is said to run version 1.99
- SSH server listens for traffic on TCP port 22

### SSH information
- IOS images that support SSH will have 'K9' in their name
- Cisco exports NPE (No payload Encryption) IOS images to countries that have restrictions on encryption technologies
- NPE IOS images do not support cryptographic features such as SSH
- You need to generate RSA public and private key pair to enable SSH (and of at least 768 bts for SSHv2)
- The keys are used for data encryption and decryption, authentication, etc.

### SSH configuration VTY lines
1. Configure host name
2. Configure DNS domain name - this is for FDQN = host name + domain name
3. Generate RSA key pair
4. Configure enable PW, username/PW
5. Enable SSHv2 (only)
6. Configure VTY lines
- connect: ssh -l username ip-address or username@ip-address

| Number | Reason                                                                                                                                                                                                                                   | Commands                                                                           |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1      | Configure the host name to be used in FDQN                                                                                                                                                                                               | R(config)# hostname \<name>                                                        |
| 2      | Configure a domain name for FDQN (fully qualified domain name - host name + domain name). The FDQN of the device is used to name the RSA keys<br>                                                                                        | R(config)# ip domain name \<domain_name>                                           |
| 3      | Generate the RSA keys. You can add modulus and length in advance or it will ask you. The size of the modulus must be at least 768 or greater. We can just use 2048. Greater key lengths take longer to generate but are much more secure | R(config)# crypto key generate rsa \[modulus] \[length]                            |
| 4      | Configure enable PW, username/PW                                                                                                                                                                                                         | R(config)#enable secret \<secret><br><br>R(config)#username \<user> secret \<pass> |
| 5      |                                                                                                                                                                                                                                          | R(config)#ip ssh version 2                                                         |
|        |                                                                                                                                                                                                                                          |                                                                                    |
|        | show the SSh status, version, and other info                                                                                                                                                                                             | R# show ip ssh                                                                     |
|        |                                                                                                                                                                                                                                          |                                                                                    |