Firewall Configuration CMD's: 
vyos@fw01-jacob:~$ ./config-commands.sh
* ## Interface

* set interfaces ethernet eth0 address '10.0.17.116/24'
* set interfaces ethernet eth0 description 'SEC350-WAN'
* set interfaces ethernet eth1 address '172.16.50.2/29'
* set interfaces ethernet eth1 description 'JACOB-DMZ'
* set interfaces ethernet eth2 address '172.16.150.2/24'
* set interfaces ethernet eth2 description 'JACOB-LAN'
* ## System
* set system host-name 'fw01-jacob'
* set system name-server '10.0.17.2'
* set system syslog host 172.16.50.5 facility authpriv level 'info'
* ## Protocols
* set protocols rip interface eth2
* set protocols rip network '172.16.50.0/29'
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* ## Service
* set service dns forwarding allow-from '172.16.50.0/29'
* set service dns forwarding allow-from '172.16.150.0/24'
* set service dns forwarding listen-address '172.16.50.2'
* set service dns forwarding listen-address '172.16.150.2'
* set service dns forwarding system
* set service ssh listen-address '172.16.150.2'
* ## Zone
* set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
* set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
* set zone-policy zone DMZ interface 'eth1'
* set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
* set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
* set zone-policy zone LAN interface 'eth2'
* set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
* set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
* set zone-policy zone WAN interface 'eth0'
* ## Firewall
* set firewall name DMZ-to-LAN default-action 'drop'
* set firewall name DMZ-to-LAN enable-default-log
* set firewall name DMZ-to-LAN rule 1 action 'accept'
* set firewall name DMZ-to-LAN rule 1 state established 'enable'
* set firewall name DMZ-to-LAN rule 10 action 'accept'
* set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications with wazuh server'
* set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
* set firewall name DMZ-to-LAN rule 10 destination port '1514-1515'
* set firewall name DMZ-to-LAN rule 10 protocol 'tcp'
* set firewall name DMZ-to-WAN default-action 'drop'
* set firewall name DMZ-to-WAN enable-default-log
* set firewall name DMZ-to-WAN rule 1 action 'accept'
* set firewall name DMZ-to-WAN rule 1 state established 'enable'
* set firewall name DMZ-to-WAN rule 999 action 'accept'
* set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'
* set firewall name LAN-to-DMZ default-action 'drop'
* set firewall name LAN-to-DMZ enable-default-log
* set firewall name LAN-to-DMZ rule 1 action 'accept'
* set firewall name LAN-to-DMZ rule 1 state established 'enable'
* set firewall name LAN-to-DMZ rule 10 action 'accept'
* set firewall name LAN-to-DMZ rule 10 description 'Allow HTTP from LAN to web01'
* set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
* set firewall name LAN-to-DMZ rule 10 destination port '80'
* set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
* set firewall name LAN-to-DMZ rule 20 action 'accept'
* set firewall name LAN-to-DMZ rule 20 description 'ssh from mgmt01 to DMZ'
* set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
* set firewall name LAN-to-DMZ rule 20 destination port '22'
* set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
* set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
* set firewall name LAN-to-WAN default-action 'drop'
* set firewall name LAN-to-WAN enable-default-log
* set firewall name LAN-to-WAN rule 1 action 'accept'
* set firewall name WAN-to-DMZ default-action 'drop'
* set firewall name WAN-to-DMZ enable-default-log
* set firewall name WAN-to-DMZ rule 1 action 'accept'
* set firewall name WAN-to-DMZ rule 1 state established 'enable'
* set firewall name WAN-to-DMZ rule 10 action 'accept'
* set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
* set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
* set firewall name WAN-to-DMZ rule 10 destination port '80'
* set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
* set firewall name WAN-to-DMZ rule 20 action 'accept'
* set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'
* set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'
* set firewall name WAN-to-DMZ rule 20 destination port '22'
* set firewall name WAN-to-DMZ rule 20 protocol 'tcp'
* set firewall name WAN-to-DMZ rule 20 source address '10.0.17.0/24'
* set firewall name WAN-to-LAN default-action 'drop'
* set firewall name WAN-to-LAN enable-default-log
* set firewall name WAN-to-LAN rule 1 action 'accept'
* set firewall name WAN-to-LAN rule 1 state established 'enable'


## Setting up NGinx Web Server: 
- The first step is to open up the firewall so we can install necessary packages: 

Before Changes: 

![image](https://user-images.githubusercontent.com/71035380/222485383-13759dff-904e-46d4-b728-d1867edf0fd7.png)

After Changes: 

![image](https://user-images.githubusercontent.com/71035380/222486082-89c52b3d-28b9-4592-83f5-c44ea72dd1b3.png)


We also have to allow jump to reach out to the internet. To do this we must edit DMZ-to-WAN firewall and include rule 999. We did this in the past for web01 but now we must do it for jump. 

![image](https://user-images.githubusercontent.com/71035380/222487200-3b82af89-b581-4c87-84bf-fd0bdde3a864.png)

See changes in address for rule 999^ 

Even after altering the firewall rules, I could not install necessary packages/updates, so I ran: 
- `sudo apt-get update` // installs needed update 
- `sudo apt install nginx`// will install nginx 
The downloads should finish now. I can now go to mgmt01 and navigate to jump's web page: 

![image](https://user-images.githubusercontent.com/71035380/222490210-82f429ea-9de5-4458-8948-2afebb355e6a.png)

Resource for this part of test: 

https://ubuntu.com/tutorials/install-and-configure-nginx#3-creating-our-own-website 


For Jump on LAN: 

Took snapshot of Jump. Afterwards I placed the network adapter to LAN from DMZ. 
I entered jumps netplan file: 
-`sudo vim /etc/netplan/00-installer-config.yaml` 

At first the conf file looked like this: 

![image](https://user-images.githubusercontent.com/71035380/222493084-953373ef-adb6-4643-8135-c34dccacffb6.png)


After changes: 

![image](https://user-images.githubusercontent.com/71035380/222494216-4dcedd10-4b55-4349-b947-25c0ae858b9c.png)

- `sudo netplan try` // MAKE SURE TO RUN THIS AFTER CHANGING NETPLAN CONF FILE OR ELSE NO INTERNET 


## Jump Machine / WKS01 DHCP Config: 
This was the IP address configuration for wks01 before hand: 

![image](https://user-images.githubusercontent.com/71035380/222504135-4860d5ce-0088-47e9-ae19-72248f20e07c.png)

To be able to obtain a ip through DHCP on weks01 we had to install a dhcp server onto jump. I placed jump onto the LAN adapter, from DMZ. Then  I followed this guide: https://www.linuxfordevices.com/tutorials/ubuntu/dhcp-server-on-ubuntu To install the server onto jump. 

- `sudo apt install isc-dhcp-server` // install server to jump 
- `sudo vim /etc/dhcp/dhcpd.conf`// This is the config file location for the dhcp server. I made the pool in  this file: 

![image](https://user-images.githubusercontent.com/71035380/222506974-f732c1c5-5412-4280-adbd-0e4a7ada0913.png)


- `sudo vim /etc/default/isc-dhcp-server` // This is where I binded the dhcp service to the interface: `ens160`: 

![image](https://user-images.githubusercontent.com/71035380/222507083-2947295e-a8b8-41b3-9537-7095fedbf76b.png)

Once the changes were made I had to restart the service with: 
- `sudo systemctl restart isc-dhcp-server.service`
- `sudo systemctl status isc-dhcp-server.service`

Then I navigated to wks01 and ran: 
- `ipconfig /release`
- `ipconfig /renew`

I was able to ping google.com then with an automatically obtained ipv4 address. Resource: 
https://www.linuxfordevices.com/tutorials/ubuntu/dhcp-server-on-ubuntu 

## Keyless login WKS01 --> MGMT01
Used PuTTY
- From wks01 I tested that I could connect to mgmt01 by starting a session with: 
- Host Name/IP: `172.16.150.10` Port: `22`
- Loaded the session and pressed data in the categories on my left and entered the username as: `jacob`

![image](https://user-images.githubusercontent.com/71035380/223895754-4787c9ca-025e-4e83-a8bd-86cc96176256.png)

- Then I closed the session and opened PuTTy Key Generator
- From the opening page I Selected RSA as the key to generate, then simply pressed: Generate. Make sure to move cursor around
- I right clicked the desktop of wks01 and selected 'new' and 'folder' naming is: `Keys` 
- I then returned to the Putty Key Generator and pressed save public key. I stored it in the Keys folder named as: `MyPublicKey`
- I then returned to the Putty Key Generator and pressed save private key. I pressed yes in response to the prompt since I want this to be passwordless. I stored it in the Keys folder named as: `MyPrivateKey`
- I opened Putty Key Generator and selected & copied all of the text under: 

![image](https://user-images.githubusercontent.com/71035380/223896904-d14316b2-0010-446a-8b0e-045880bbb48d.png)

- Then I opened PuTTy up again and reopened my session with mgmt01 (Host Name/IP: `172.16.150.10` Port: `22`) 
- From jacob@mgmt01:~$ `cd /home/jacob/.ssh/` then `ls`
- I made a authorized_keys file in the past for log01 passwordless login, so I just opened that file up. (If it was not made I would have run: `sudo mkdir ~/.ssh`, `sudo chmod 700 ~/.ssh`, `sudo vi ~/.ssh/authorized_keys`)
- Random note to install vim as text editor: `sudo apt install vim`
- Once inside of authorized_keys I pasted the public key I had just copied into the file then wrote and saved. 
- `sudo chown jacob:jacob ~./ssh -R`
- `sudo chmod 600 ~./ssh/authorized_keys`
- `sudo service ssh restart`
- Then I closed the session and reopened PuTTy. I loaded the `mgmt01` session from earlier, BUT DID NOT OPEN THE SESSION YET! First, open up in the category section: `ssh` Then selected `auth`

- Populated the file for authentication field with the file path to `MyPrivateKey`: 

![image](https://user-images.githubusercontent.com/71035380/223899447-15304d5b-4249-46ce-8df4-34e11b4b44d7.png)

- Then I navigated back to session in PuTTy and pressed open. I was greeted with: 

![image](https://user-images.githubusercontent.com/71035380/223899994-45d6f423-9510-4d20-89b8-d3d733c71172.png)

Done!
 