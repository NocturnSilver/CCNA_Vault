## Pre-configurations
- NSA recommends type 8 hashing for cisco 2013 and above. [source](https://media.defense.gov/2022/Feb/17/2002940795/-1/-1/1/CSI_CISCO_PASSWORD_TYPES_BEST_PRACTICES_20220217.PDF)

| Num | Reason                                                                                                                                     | Command                                                                                                          |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| 1   | Setup user name and password                                                                                                               | R(config) username \<user> secret \<pass>                                                                        |
| 2   |                                                                                                                                            |                                                                                                                  |
| 3   | Enter line configuration settings                                                                                                          | R(config)# line console 0                                                                                        |
| 4   | Configure a password on the console line                                                                                                   | R(config-line)#login                                                                                             |
| 5   | Require login with a local account                                                                                                         | R(config-line)# login local                                                                                      |
| 6   | Set inactivity timeout                                                                                                                     | R(config-line)# exec-timeout \<mins>                                                                             |
| 7   | Configure so that logging                                                                                                                  | R(config-line)# logging synchronous                                                                              |
| 8   | For multilayer switches and other advanced network devices<br>use type 9 hashing<br><br>For other network devices use type 5 (md5) hashing | R(config-line)# enable algorithm-type scrypt secret \<password><br><br>R(config-line)# enable secret \<password> |


## Connection to machine
1. Console
2. VTY Lines  
