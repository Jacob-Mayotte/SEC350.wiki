## Wazuh's Network Configs / FW Commands: 
- [Wazuh_Config](https://github.com/Jacob-Mayotte/SEC350/wiki/Lab-3-1-:-Segmentation#configuring-wazuh)
- FW01 Commands: 
- `set protocols rip interface eth2`
- `set protocols rip network 172.16.50.0/29` // share routes to DMZ 
- FW01 NAT FOR MGMT:
- `set nat source rule 20 description 'NAT FROM MGMT to WAN'`
- `set nat source rule 20 outbound-interface 'eth0'`
- `set nat source rule 20 source address '172.16.200.0/28'`
- `set nat source rule 20 translation address 'masquerade'`
- FW-MGMT: 
- `set protocols rip interface eth0` // share routes to the management network
- `set protocols rip network '172.16.200.0/28'`
- FW-MGMT DNS Forwarding: 
- `set service dns forwarding allow-from '172.16.200.0/28'`
- `set service dns forwarding listen-address '172.16.200.2'`
- `set service dns forwarding system`

***
## Wazuh Server: 
- From the new Wazuh machine (or via ssh from mgmt01 into Wazuh), run: `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`
- Once the installation is finished there will be a: "---Summary---" section that will state where to find the webserver, what the default username (admin) and password is. Try to take note of the password because it is difficult to find again. Documentation: [PW_MGMT_Wazuh](https://documentation.wazuh.com/current/user-manual/user-administration/password-management.html)
***
## Wazuh Agent:
- When logged in, navigate to the groups tab in the GUI: 

![image](https://user-images.githubusercontent.com/71035380/217699200-4040f94e-ed74-45cd-b98b-169126ba3b64.png)

- Select, 'add new group', and name it, 'linux'
- Now go to the agents screen, easy to find like in the screenshot above, and deploy a new agent. 
- OS: Red Hat / CentOS
- Version: Centos6 or higher
- Architecture: x86_64
- Wazuh Server Addr: 
- Groups: Linux
- Take the command provided and SSH into web01 from mgmt and run that command. 
- Command to enroll agent: `sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.10-1.x86_64.rpm`
- Once install is finished run the following commands: 
- sudo systemctl daemon-reload
- sudo systemctl enable wazuh-agent
- sudo systemctl start wazuh-agent
- Now go back to the Wazuh GUI and reload the page. Navigate to the agents page. Should see: 

![image](https://user-images.githubusercontent.com/71035380/217700652-55631b9e-77cf-48ad-81cd-b5c28707da43.png)
***
## Wazuh File Directory: 
- After looking around the web01 machine I was able to find that the Wazuh Agents are stored in: `/var/ossec/etc`. The Ossec.conf file contains the configuration for Wazuh: 

![image](https://user-images.githubusercontent.com/71035380/217703572-6a7ab4ee-4dda-464b-9bbb-86af09d154c7.png)


- Wazuh Documentation: 
- https://documentation.wazuh.com/current/user-manual/reference/centralized-configuration.html 