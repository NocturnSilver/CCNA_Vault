	#layer5

## Troubleshooting
- when you set a password using login but decided to configure the console line to require users to login using one of the configured usernames on the device - you wont be able to login using the old password because the mode will change from login to login local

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
| 4      | configure console line to require users to login using one of the configured usernames on the device | R(config-line)# login local          |
| 5      |                                                                                                      |                                      |
### local login commands
- you can configure the console line to require users to login using one of the configured usernames on the device. This means at the login from console it will demand a password directly after you press any key at the start

| Number | Reason                                                                                               | Commands                                     |
| ------ | ---------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| 1      | Enter line configuration mode. There is only a single console line, so the number is always 0        | R(config)# username \<user> secret \<secret> |
| 2      | Tell device to require user to login using one of the configured usernames on the device             | R(config-line)# login local                  |
| 3      | enable password checking                                                                             | R(config-line)# login                        |
| 4      | configure console line to require users to login using one of the configured usernames on the device | R(config-line)# login local                  |
| 5      |                                                                                                      |                                              |
|        |                                                                                                      |                                              |