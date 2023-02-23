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
- `commit` & `save`
- Ensure that Firewall LAN-to-DMZ has rule 20 (allows mgmt01 ability to ssh into any server on DMZ):

![image](https://user-images.githubusercontent.com/71035380/220974393-dfbb0acc-99a5-4f65-9773-67c58b2a940b.png)

- 

***
## Jump Machine Config: 
- Set machines network adapter to: 'DMZ' (Edit settings --> Click, 'Network Adapter', select 'DMZ')
-`sudo vim /etc/hostname` // Opens hostname conf file, changed to: `jump-jacob`
- `sudo vim /etc/netplan/00-installer-config.yaml` // Opens the netplan configuration file
Final Configuration file: 

![image](https://user-images.githubusercontent.com/71035380/220966380-b8df5fbb-35cf-428a-b602-3cc2be7ad6b0.png)

- `sudo netplan try` // will have machine apply new netplan configuration file. Make sure to reply to the output of this cmd.)
- With Champuser run: `sudo passwd` // this changes default password of champuser
- 
***
##

***
##

***