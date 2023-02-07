## Configuring wks01 & mgmt02:
*** 
- First thing I did was edit network adapters on the VM and made sure the machine was on the LAN adapter
- To change the hostname of the system, I went to System, then in the about section, I scrolled until I found, 'Rename this PC' I pressed this button and typed in: wks01-jacob. Once the new hostname was set I had to restart my machine for changes to apply. 
- To configure the network address I Right Clicked the network adapter button in the bottom right of the machine and then pressed: 'Changed adapter options'. Once here, I saw the Ethernet0 network connection. I right-clicked the connection and selected properties. My final networkk addressing configuration: 

![image](https://user-images.githubusercontent.com/71035380/216375027-afdd219c-b2e8-4fa1-95fe-77c5358d0266.png)

- Creating a named admin user: Search on windows, 'lusrmgr.msc', then select users, right-click, and create a new user. Fill out the fields needed, then add the new user to the group, 'administrators.' 
- I switched accounts to my new named user and did the ping, hostname and whoami cmd
- I then tried to navigate (from wks01) to my DMZ based webserver hosted by web01. I could not connect, so I went to web01-jacob and checked to see if httpd was running. It was not so I restarted the service, which allowed me to connect to the webserver from wks01 google.  
- I repeated the steps above for mgmt02 since it is a windows based OS vm as well. I changed the different field names and values so they were true to mgmt02. But I used the same process defined above for wks01-jacob. 
***
## Configure fw-mgmt02-jacob 
- Set ethernet interfaces:
- `set interface ethernet eth0 description SEC350-LAN`
- `set interface ethernet eth1 description SEC350-MGMT`
- `set interfaces ethernet eth0 address 172.16.150.3/24`
- `set interfaces ethernet eth1 address 172.16.200.2/28`
- `set system host-name fw-mgmt-jacob` // change system hostname
- `commit`
- `save`
- `show interfaces` // use this to see ethernet interfaces overview and make sure configs were applied
- `set protocols static route 0.0.0.0/0 next hop 172.16.150.2` // default route defined 
- `set system name-server 172.16.150.2`
- I restarted the machine just to be safe 
## RIP on FW1 & FW-MGMT: 
- From fw01-jacob I ran: 
- `set protocols rip interface eth2` // sets rip to eth2
- `set protocols rip network 172.16.50.0/29`// share routes to the dmz 
- Created a new NAT source rule to allow NAT traffic from our new mgmt network: 
- `set nat source rule 30 description "NAT FROM MGMT to WAN"`
- `set nat source rule 30 outbound-interface eth0`
- `set nat source rule 30 source address 172.16.200.0/28`
- `set nat source rule 30 translation address masquerade`
- Final new rule should look like this: 

![image](https://user-images.githubusercontent.com/71035380/216400204-a3989f6d-eaff-47b4-8665-a8628c037de4.png)

- Now continue with configuring fw-mgmt02-jacob:
- From fw-mgmt02-jacob I ran: 
- `set protocols rip interface eth0`// set rip to eth0
- `set protocols rip network 172.16.200.0/28`// share routes to the mgmt network 
- Tell fw-mgmt02-jacob to forward DNS requests from the mgmt network:
- `set service dns forwarding listen-address 172.16.200.2`
- `set service dns forwarding allow-from 172.16.200.0/28`
- `set service dns forwarding system`
- 'commit'
- 'save'
- Once finished we should be able to navigate to web01 and ping google.com without dropping any packets

*** 
## Configuring Wazuh
- Placed on mgmt network adapter
- `passwd` // changes default pw for admin 
- `sudo adduser jacob` // add user jacob
- `sudo usermod -aG sudo jacob` // adds jacob to sudo group 
- `sudo hostnamectl set-hostname rw01-jacob` // set hostname
- `sudo vim /etc/netplan/00-installer-config.yaml .` //file path to netplan configuration files
- Very carefully I edited this netplan config file, the final product: 

![image](https://user-images.githubusercontent.com/71035380/217116286-677a7a33-a012-4a23-addd-f8753ddf47ce.png)

- After configuring this I ran the following command to ensure these settings applied: `sudo netplan apply`
- I rebooted the box and ensured connectivity by pinging google then curling by web server 
*** 
## Update client logging configurations
- On web01 I navigated to rsyslog conf file: `sudo vim /etc/rsyslog.d/sec350.conf`
- I commented out the line in the screenshot below: 

![image](https://user-images.githubusercontent.com/71035380/217350818-3f7c48f6-23df-4bfd-a0e0-b3ad60abd5de.png)
- SAved the changes, Then I restarted the machine
- on fw01 I navigated to: `sudo vi /etc/rsyslog.d/vyos-rsyslog.conf`
- I commented out the following line: 
![image](https://user-images.githubusercontent.com/71035380/217350276-76d4bc51-9680-4cfe-a9f7-7365d6905915.png)
- Commit, save - then I restarted the machine
***
## fw-mgmt & fw01 configurations at this point: 
- For this deliverable I ssh'd from mgmt01 into both vyos firewalls
- Once in I ran: `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"`
- fw01-jacob configs: 

![image](https://user-images.githubusercontent.com/71035380/217356472-38eab117-7bcf-4f5a-b528-72b73a0c1d58.png)

- fw-mgmt-jacob configs: 

![image](https://user-images.githubusercontent.com/71035380/217356352-3978f848-9b48-45b5-9d89-2afaf4a4d9b3.png)
