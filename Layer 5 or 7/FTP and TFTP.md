#layer5

## Context
### Problem-Solution
- problem: how do we transfer files from one node to another?
- solution: FTP and TFTP were made to transfer files.
### Information
-  the most common use for FTP and TFTP as a network engineer is in the process of upgrading the operating system of a network device
	- you can use FTP/TFTP
	- you can use FTP/TFTP to download the newer version of IOS from a server, and then reboot the device with the new IOS image.
- both FTP and TFTP use a client server model
- clients can use FTP or TFTP ro copy file to/from a server

## Troubleshooting
1. The router will use the first IOS file it finds in flash
2. You need to know the name of the file in advance for TFTP
3. Passive mode is needed if client is behind a firewall
## Usual steps to get new IOS image
1. Get the IOS image from Cisco server
2. Put the IOS image on a server reachable by the device to be updated
3. Use FTP/TFTP to copy the file into the flash memory of the device

## FTP and TFTP Comparison Summary

|                | FTP                                                                          | TFTP                                                                                             |
| -------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Port           | TCP 20 - data<br>TCP 21 - Control<br>connection-based communication          | UDP - 69<br>connectionless communication<br>basic form of connection is used within the protocol |
| limitations    | Clients can use FTP commands to perform various actions, not just copy files | clients can only copy files to/from the server                                                   |
| authentication | Username/PW authentication                                                   | No authentication                                                                                |
| encryption     | No encryption                                                                | No encryption                                                                                    |
| complexity     | More complex                                                                 | simpler                                                                                          |

## FTP (File Transfer Protocol) - uses TCP 20 and 21
### Problem-Solution
- Problem: Need a way to navigate, list, and modify files
- Solution: FTP
### When to use
- file transfer that involves authentication (user/PW) but no encryption
- clients need to navigate file directories, modify directories, list files, etc.
### Summary
- Standardized in 1971
- no encryption
- Upgrades to file transfer that are more secure
	- FTPS - FTP over SSL/TLS
	- SFTP - SSH File Transfer protocol (greater security)
- Client sends FTP commands to perform the functions

### Mechanics
- FTP uses two types of connections:
	- FTP control (21)  - established and used to send FTP commands and replies
	- FTP data (20) - When files or data are to be transferred, FTP data connections are established and terminated as needed
- Active mode
	- server initiated the data (TCP) connection
	- default method of establishing FTP data connections is active mode
- Passive mode
	- client initiated the data (TCP) connection
	- this is necessary when the client is behind a firewall, which could block the incoming connection from the server
	- firewalls usually dont permit outside devices to initiate connections.

## TFTP (Trivial File Transfer Protocol) - UDP port 69
### Problem-Solution
- Problem: need a more simple version of FTP
- Solution: TFTP
### When to use
- when the environment is controlled
- to transfer small files quickly
- lightweight and simplicity is needed
### Summary
- standardized in 1981, released after ftp, use when simplicity is needed compared to the heavier FTP
- only has basic features compared to ftp hence the 'trivial'
- only allows client to copy a file to or from a server
- no encryption and authentication (username/PW) - servers will respond to all TFTP requests.
- Has built-in features to solve the unreliability and no-retransmission in UDP

### Mechanics
- every TFTP data message is acknowledged.
	- server will send an ACK if client is transferring file to server
	- client will send an ACK if server is transferring file to client
- Lock-step communication
	- client and server alternately send a message and then wait for a reply
	- retransmissions are sent as needed
	- A timer is used to indicate if an expected message isn't received in time. The waiting device will resend it previous message
- Three phases
	1. Connection - TFTP client sends a request to the server, and the server responds back, initialising the connection
	2. Data Transfer - The client and server exchange the TFTP messages. One sends data and the other sends acknowledgements
	3. Connection Termination - After the last data message has been sent, a final acknowledgement is sent to terminate the connection.

### TFTP TID (not part of exam but good to know)
- to follow this discusssion assume this format to_client/server(src, dst)
- when the client sends the first message to the server, the destination port is UDP 69 and the source is a random ephemeral port 
	- to_server(50000, 69)
- this random port is called a 'transfer identifier' (TID) and identifies the data transfer
- the server then also selects a random TID to use as a the source port when it replies, not 69
	- to_client(60000, 50000)
	- to_server(50000, 60000)
- When the client sends the next message, the destination port will be the server's TID, not 69
	- to_client(60000, 50000)

## IOS File Systems
- a file system is a way of controlling how data is stored and retrieved
- you can view the file system of a Cisco IOS device with 'show file systems'
### Parts of the IOS File Systems
1. Disk - storage device such as flash memory
2. Opaque - Used for internal functions
3. Nvram - Internal NVRAM. The startup-config file is stored here.
4. Network - Represents the external file systems, for example external FTP/TFTP servers.,

## Upgrading Cisco IOS

| Number | Reason                                                                                                                                                                                                                 | Command                                                                         |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1      | Check the current IOS and its version                                                                                                                                                                                  | R# show version                                                                 |
| 2      | View the contents of flash<br>1. can be used to check available OS<br>The router will use the first IOS file it finds in flash                                                                                         | R# show flash                                                                   |
| 3      | 1. Copy files using TFTP<br>src: tftp/ftp<br>dst: flash:<br><br>2. Enter TFTP server IP<br>3. Enter file name on the server<br>note: you need to know the file name on the server beforehand (TFTP)<br>4. Save file as | R# copy \<source> \<destination>                                                |
| 4      | Copy Files using FTP<br>1. Configure the FTP username/password                                                                                                                                                         | 1. R#(config)# ip ftp username \<user><br>R#(config)# ip ftp password \<PW><br> |
| 5      | Change boot order to force system to boot using the selected IOS file                                                                                                                                                  | R(config)# boot system \<filepath>                                              |
| 6      | Delete the uncessary IOS. The filepath is usually written as "flash:___.bin"                                                                                                                                           | R# delete \<filepath>                                                           |





