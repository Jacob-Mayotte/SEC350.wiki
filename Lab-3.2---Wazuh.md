## Wazuh's Network Configs: 
- [Wazuh_Config](https://github.com/Jacob-Mayotte/SEC350/wiki/Lab-3-1-:-Segmentation#configuring-wazuh)
***
## Wazuh Server: 
- From the new Wazuh machine (or via ssh from mgmt01 into Wazuh), run: `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`
- Once the installation is finished there will be a: "---Summary---" section that will state where to find the webserver, what the default username (admin) and password is. Try to take note of the password because it is difficult to find again. Documentation: [PW_MGMT_Wazuh](https://documentation.wazuh.com/current/user-manual/user-administration/password-management.html)

- When logged in, navigate to the groups tab in the GUI: 
