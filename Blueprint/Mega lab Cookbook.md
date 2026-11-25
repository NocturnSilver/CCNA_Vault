## Pre-configurations

| Num | Reason                                                                                                                                     | Command                                                                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| 1   | Enter line configuration settings                                                                                                          | R(config)# line console 0                                                                                    |
| 2   | Configure a password on the console line                                                                                                   | R(config-line)#login                                                                                         |
| 3   | Require login with a local account                                                                                                         | R(config-line)# login local                                                                                  |
| 4   | Set inactivity timeout                                                                                                                     | R(config-line)# exec-timeout \<mins>                                                                         |
| 5   | Configure so that logging                                                                                                                  | R(config-line)# logging synchronous                                                                          |
| 6   | For multilayer switches and other advanced network devices<br>use type 9 hashing<br><br>For other network devices use type 5 (md5) hashing | R(config-if)# enable algorithm-type scrypt secret \<password><br><br>R(config-if)# enable secret \<password> |


## Connection to machine
1. Console
2. VTY Lines  
