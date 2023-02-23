***
## Remove Static Route from RW01: 
- `ip route` // returns the set default routes
- `sudo ip del {Insert_IP_To_Deleted_Here}` // command to delete a static route 
- Image below shows commands in use: 

![image](https://user-images.githubusercontent.com/71035380/220955244-22fdc2af-6667-4e06-9165-e9ba13ae0e21.png)


***
## Port Forwarding Configuration: 
- From mgmt01-jacob ssh into fw01-jacob. 
I ran the following commands to set the NAT destination rule: 
- `set nat destination rule 10 destination port 80` 
- `set nat destination rule 10 inbound-interface eth0`
- `set nat destination rule 10 protocol tcp`
- `set nat destination rule 10 translation address 172.16.50.3`
- `set nat destination rule 10 translation port 80`
- `set nat destination rule 10 description HTTP->WEB01`
Finished Config: 

![image](https://user-images.githubusercontent.com/71035380/220972570-da5aa74c-b143-41b2-bc66-f4d67d4b3957.png)

Firewalls and SSH Configuration: 
- `set service ssh listen-address 172.16.150.2` // This sets the ssh listen address to the LAN interface
- `del service ssh listen-address 0.0.0.0` // deletes the listen-address that was set for all interfaces 
- `show service` // will provide output of dns & ssh allow-from/listen-addresses

![image](https://user-images.githubusercontent.com/71035380/220975435-afd233e3-27d2-412f-b266-3807f5fb3bf4.png)

- `commit` & `save`
- Ensure that Firewall LAN-to-DMZ has rule 20 (allows mgmt01 ability to ssh into any server on DMZ): `show firewall name LAN-to-DMZ`

![image](https://user-images.githubusercontent.com/71035380/220974393-dfbb0acc-99a5-4f65-9773-67c58b2a940b.png)

Now in response to the part of the lab, "Port Forward TCP/22 -> Jump". On fw01 I configured rules to allow for WAN-to-Jump with the following cmds: 
- `set nat destination rule 20 destination port 22`
- `set nat destination rule 20 inbound-interface eth0`
- `set nat destination rule 20 protocol tcp`
- `set nat destination rule 20 translation address 172.16.50.4`
- `set nat destination rule 20 translation port 22`
- `set nat destination rule 20 description WAN->JUMP`
Finished config: 

![image](https://user-images.githubusercontent.com/71035380/220977346-6d272e80-0a05-4f10-9b16-fcefe4e5f6c6.png)


Last but not least, we must edit the firewall rule WAN-to-DMZ:
- `set firewall name WAN-to-DMZ rule 20 action 'accept'`
- `set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'`
- `set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'`
- `set firewall name WAN-to-DMZ rule 20 destination port 22`
- `set firewall name WAN-to-DMZ rule 20 protocol 'tcp'`
- `set firewall name WAN-to-DMZ rule 20 source address 10.0.17.0./24`
***
## Jump Machine Config: 
- Set machines network adapter to: 'DMZ' (Edit settings --> Click, 'Network Adapter', select 'DMZ')
-`sudo vim /etc/hostname` // Opens hostname conf file, changed to: `jump-jacob`
- `sudo vim /etc/netplan/00-installer-config.yaml` // Opens the netplan configuration file
Final Configuration file: 

![image](https://user-images.githubusercontent.com/71035380/220966380-b8df5fbb-35cf-428a-b602-3cc2be7ad6b0.png)

- `sudo netplan try` // will have machine apply new netplan configuration file. Make sure to reply to the output of this cmd.)
- With Champuser run: `sudo passwd` // this changes default password of champuser
Next I created a named user: 
- `sudo adduser jacob` // makes user jacob
- `sudo usermod -aG sudo jacob` // sets user jacob to sudo group
- `sudo reboot` // reboot machine
Once rebooted, I logged into Jacob & deleted champuser: 
- `sudo deluser champuser`
Then I created a jump user that I will be logging into with a key: 
- `sudo useradd -mk /etc/skel -s /bin/bash -d /home/jacob-jump jacob-jump` // creates a new user account named "jacob-jump" with a home directory of /home/jacob-jump, a login shell of /bin/bash, and default configuration files copied from /etc/skel, as well as sudo priv's. 
- `sudo -i` // elevate to root
- `cd /home/jacob-jump` // move to specified directory
- `mkdir .ssh` //makes the .ssh directory

***
## Key Generation on rw01
- First I made a directory on rw01 to store the keys in:
- `cd /home/jacob`
- `mkdir keys` // makes new directory named keys
- `ssh-keygen -C "rw01 jump keys"` // This will generate a public/private key pair. 
Go through the output and respond to only where to store the keys, it should look like this: 

![image](https://user-images.githubusercontent.com/71035380/220981749-045d5420-377b-41cc-88d8-20accaac562d.png)

- Leave passphrase empty!
- ``
***
##

***