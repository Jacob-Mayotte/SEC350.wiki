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
## Next I needed to install Chrome Remote Desktop: 
- Followed the tutorial provided:
[Tutorial](https://drive.google.com/file/d/1PtIapEh_NQN79-nPWrBeVWiTEv5u3tuQ/view?usp=sharing)
- Once configured, I returned to my host machine and opened the remote chrome desktop extension. I then was able to open mgmt01, and ssh into log01. 
- To ssh I ran `ssh jacob@172.16.50.5`
*** 
## SSH-Key-Based-Authentication Configuration
- I configured ssh key-based authentication from mgmt01 to log01. I used [Setup-ssh-keys] (https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-20-04)
- On Log01 (The machine I want to ssh into), I ran, `ssh-keygen` // this will create both public and private rsa key pairs.
- For passwordless log in, make sure to not enter any passphrase. 
- I then ran, `ssh-copy-id jacob@172.16.150.10` // this copies the appropriate key to mgmt01-jacob
- I exited log01-jacob and navigated to mgmt01-jacob. 
- From mgmt01 I ran,  `ssh-keygen` // once again created keys this time for mgmt01
- Then I copied the mgmt01 keys to log01 with: `ssh-copy-id jacob@172.16.50.5`
- I responded to the prompts, mainly pressing enter, once finished I just simply ssh'd into log01 from mgmt01 without a password. 

