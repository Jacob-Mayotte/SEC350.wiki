## MGMT01 Config
***
- Put the network adapter on my lan via edit settings for the machine
- To assign an IP I used nmtui, my final conf: 

![image](https://user-images.githubusercontent.com/71035380/216185769-a9cd7002-d04e-492d-b410-97a392268e59.png)

- I changed the default password with `passwd`
- Added a new user with the following commands: 
- `sudo adduser jacob`// creates user jacob
- `sudo usermod -aG sudo jacob` // adds jacob to sudo group
- Set a new hostname with: 'sudo hostnamectl set-hostname mgmt01-jacob'
- I restarted the machine and made sure changes applied
*** 
## NAT Source Rules for MGMT01: 
- Navigated to fw01 
- I needed to create a new source rule for the LAN, did this with the following: 
- `set nat source rule 20 description "NAT FROM LAN TO WAN"`
- `set nat source rule 20 outbound-interface eth0`
- `set nat source rule 20 source address 172.16.150.0/24`
- `set nat source rule 20 translation address masquerade`
- `commit`
- `save`
*** 
## DNS Forwarding entry: 
- Still on fw01
- Needed to add a DNS forwarding entry so I ran the following: 
- `set service dns forwarding listen-address 172.16.150.2`
- `set service dns forwarding allow-from 172.16.150.0/24`
- `set service dns forwarding system`
- `commit`
- `save`
***
## 