## Wazuh's Network Configs: 
- [Wazuh_Config](https://github.com/Jacob-Mayotte/SEC350/wiki/Lab-3-1-:-Segmentation#configuring-wazuh)
***
## Wazuh Server: 
- From the new Wazuh machine (or via ssh from mgmt01 into Wazuh), run: `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`
- Once the installation is finished there will be a: "---Summary---" section that will state where to find the webserver, what the default username (admin) and password is. Try to take note of the password because it is difficult to find again. Documentation: [PW_MGMT_Wazuh](https://documentation.wazuh.com/current/user-manual/user-administration/password-management.html)
***
## Wazuh Agent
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
- 
- 