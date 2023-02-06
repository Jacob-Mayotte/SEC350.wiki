Lab 1.1 Routing and DMZ
***
Step 1: Logged into VCenter via HTML5 client. I made sure that I had the machines that I was expecting. I opened the settings for rw01, and made sure the Network Adapter 1 = SEC350-WAN. I powered on the machine, opened the terminal and began configurations: 
***
* Secure your champuser default account by changing the password:'passwd' 
* Add a new sudo user called yourname: 'sudo adduser jacob' 
* Add user to sudo group: sudo usermod -aG sudo jacob
* Set your hostname: 'sudo hostnamectl set-hostname rw01-jacob' 
* Make sure you have a static ip that matches the one in the IP assignments spreadsheet: 'ip a'
* I did not have an  IP so I had to assign one with nmtui: 'nmtui' I assigned the IP address in the nmtui wizard. At first it did not work, I checked the settings again and noticed I had forgot a subnet mask. I added /24 (CIDR Mask). I also changed the IPv4 mode from 'Automatic' to 'manual'
![image](https://user-images.githubusercontent.com/71035380/213498751-ed4ce480-5708-4575-b16c-a4100810de71.png)
***
Step 2: Configuring basic routing on fw01
* Adjusted network adapters in the machines settings to meet lab criteria. Network Adapter 1: SEC350-01-WAN. Network Adapter 2: SEC350-01-DMZ-Jacob
Network Adapter 3: SEC350-01-LAN-Jacob
- (Pulled from Lab 1.1): "VyOS configuration is very similar to Cisco.  Changes are made to the running configuration by entering “configure” mode.  These changes are applied to the running configuration via “commit”.  The changes persist after reload only if you “save” them.  You leave configuration mode via the “exit” command." 
* Powered machine on - began to set hostname: set system host-name [new_hostname_to_be_set]"
- Interface Assignment: 
- Check interfaces with: 'show interfaces'
- If wanting to delete interfaces run: 'delete interfaces ethernet eth{} address dhcp'
- I then set descriptions for each interface before assigning IP's: 'configure set interfaces ethernet eth0 description [description to be set]'
- followed by 'commit' 'save' 'exit'
- I then added IP's to each individual interface with the following command: 'set interfaces ethernet ethX address IPADDRESS/MASK'
- I then set the default gateway/dns server to the SEC350-Gateway Firewall on the machine by running: 'set protocols static route 0.0.0.0/0 next-hop 10.0.17.2' followed by the cmd: 'set system name-server 10.0.17.2' followed by commit and save. 
- I pinged google which was successful, moving onto next part in lab. 
***
Step 3: Configuring web01
- First I set the changed the password for the root account by running: 'passwd' 
- Then I changed the hostname by running: 'hostnamectl set-hostname web01-jacob'
- I then added my own sudo account by running: 'adduser jacob' - 'passwd jacob' - 'usermod -aG wheel jacob' 
- Then I logged into my new sudo account
- I opened nmtui, and set the ip address to the assigned address. I set the broadcast and then my DNS server address to: 172.16.50.2
- Checked if I could ping the fw01 DMZ interface address. I could so I kept going. 
*** 
Step 4: Configuring fw01 for NAT and DNS forwarding on fw01: 
- 'configure'
- 'set nat source rule 10 description "NAT FROM DMZ to WAN"'
- 'set nat source rule 10 outbound-interface eth0'
- 'set nat source rule 10 source address 172.16.50.0/29'
- 'set nat source rule 10 translation address masquerade'
- 'commit'
- 'save'
- Verified configuration with: 'show nat source rule 10'
- Then I pinged 8.8.8.8, 100% completion rate, tried by hostname but failed
***
Step 5: Configuring fw01 for DNS forwarding
- Tell fw01 to forward DNS requests from the DMZ interface: 
- 'set service dns forwarding listen-address 172.16.50.2'
- 'set service dns forwarding allow-from 172.16.50.0/29'
- 'set service dns forwarding system'
- 'commit' 
- 'save'
- Once finished we should be able to navigate to web01 and ping google.com without dropping any packets
*** 
Step 6: Configuring log01 VM:
- The first step is to reset the root password with the command: 'passwd'
- I then ran, 'adduser jacob' // adding a new user named jacob
- I ran 'sudo passwd jacob' // change password for new user
- I then navigated to the sudoers (/etc/sudoers) file, 'visudo' from root 
- Added the following to the file: 
![image](https://user-images.githubusercontent.com/71035380/214694160-354a7dc7-2639-4d03-8d5d-e5c1278e2e8b.png)

- Now I can verify if jacob is in the sudoers group by switching to that account and running 'sudo ls /root'
- If it worked I should be able to see the files in the directory /root

- Once completed I entered the nmtui interface and configured the IP address 
- Important: Set the broadcast address to the DMZ zone address. For me, it was 172.16.50.2
- I set my new hostname via the wizard as well
- Then I pinged google.com and received all packets as expected.
*** 
Step 6: Configuring httpd on web01: 
- To install httpd: 'sudo yum install httpd'
- Then start the service with: 'sudo systemctl start httpd'
- Check status: 'sudo systemctl restart httpd'
- I need to set a static route on rw01 to be able to navigate to the apache test page:
- To do this I went to rw01 VM and selected network connections, pressed, 'edit connections', and press the` 'IPv4 Settings' tab. Then I pressed the 'routes' button. I added the route: 
![image](https://user-images.githubusercontent.com/71035380/214704946-567e787b-6fbe-4784-aa29-ab60b4762282.png)
- To check if the settings applied I navigated to the test page: 172.16.50.3
- I have a successful connection meaning configurations applied
*** 
Step 7: Configuring rsyslog services on log01
- First on log01 install rsyslog: 'sudo yum install rsyslog' 
- Now I need to open up the correct ports so I ran: 
- firewall-cmd --permanent --add-port=514/udp
- firewall-cmd --permanent --add-port=514/tcp
- Check to see if the ports are listening with: 'netstat -tupan | grep 514'
- Now navigate to web01 and install rsyslog here as well: 
- install rsyslog: 'sudo yum install rsyslog' 
- I then made a new file with: 'sudo vi /etc/rsyslog.d/sec350.conf'
- Added the following line: 'user.notice @172.16.50.5'
- I restarted both machines (web01 & Log01)
- First on Log01 set up the local logger utility: 'logger -t test TESTFROMWEB01TOLOG01'
- Then I ran from Web01: 'logger -t test TESTFROMWEB01TOLOG01' (after restarting rsyslog services)
- I was able to see the test in the logs on log01 with: 'sudo tail /var/log/messages'
*** 
Step 8: SSH
- Simply ran ssh command with: ssh@[IP to SSH to]