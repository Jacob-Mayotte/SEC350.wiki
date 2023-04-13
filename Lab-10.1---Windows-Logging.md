## Installation of Active Directory on MGMT02: 
- Not going in depth here sense it is muscle memory at this point, I used the Server Manager GUI on MGMT02. I followed the following guide: [AD Configuration](https://computingforgeeks.com/how-to-install-active-directory-domain-services-in-windows-server/)
- This link provided me with the ports necessary to allow for AD domains/trusts: [Ports Needed](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/config-firewall-for-ad-domains-and-trusts)
---
## Firewall Changes: 
I used the following sources to guide me through adding port groups to the vyos fw: 
- [VYOS FW Config Rule Sets](https://docs.vyos.io/en/latest/configuration/firewall/general.html#rule-sets)
---
### FW-MGMT: 
- The following commands set specific ports to a port group: The two groups in my instance were PORT-TCP-AD, and PORT-UDP-AD:
```
set firewall group port-group PORT-TCP-AD port '135'
set firewall group port-group PORT-TCP-AD port '464'
set firewall group port-group PORT-TCP-AD port '49152-65535'
set firewall group port-group PORT-TCP-AD port '389'
set firewall group port-group PORT-TCP-AD port '636'
set firewall group port-group PORT-TCP-AD port '3268'
set firewall group port-group PORT-TCP-AD port '3269'
set firewall group port-group PORT-TCP-AD port '53'
set firewall group port-group PORT-TCP-AD port '88'
set firewall group port-group PORT-TCP-AD port '445'
set firewall group port-group PORT-UDP-AD port '123'
set firewall group port-group PORT-UDP-AD port '464'
set firewall group port-group PORT-UDP-AD port '389'
set firewall group port-group PORT-UDP-AD port '53'
set firewall group port-group PORT-UDP-AD port '88'
```
- The port groups were then added to new rules: 
- The rule below is for our TCP ports group:
![image](https://user-images.githubusercontent.com/71035380/231618344-3c0a93ec-9c4d-4ad0-9067-65ba3ab552b6.png)
---
- The rule below is for our UDP ports group: 
![image](https://user-images.githubusercontent.com/71035380/231618391-5a3a9d45-ce0e-4206-a13f-83294e08cfc0.png)

## WKS01 Onto Jacob.Local (Domain)
- After creating the domain we have to add the domain to our DHCP server config file (dhcpd.conf): 

![image](https://user-images.githubusercontent.com/71035380/231618793-77672174-5737-4eb0-8fa4-03a5d9b444bb.png)

- As you can see, jacob.local was added. I also ran: `sudo systemctl restart isc-dhcp-server.service` to restart the dhcp server.
- Once the service restarted, I navigated to WKS01, and followed: [To join a domain](https://www.itechguides.com/join-windows-10-to-domain/)
- Wks01 was successfully apart of jacob.local

## Wazuh Agent Install: 
- For the WKS01 machine, I just emailed myself the following: 
`Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.10-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.10.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.10.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='Windows'`
`NET START Wazuhsvc`
- For the mgmt02 agent, I used traveler to RDP to mgmt02. I have RCD set up for traveler, so I just copied the above commands and pasted them into an elevated powershell session. 
- I did have an issue here, it kept saying this requires elevated privileges. When I made my domain I did not make a domain admin, so from server manager make sure to do this. I also forgot to add a rule 999, to fw-mgmt to allow for mgmt02 to reach out to the internet and grab the Wazuh install package. I added the following rule: 

![image](https://user-images.githubusercontent.com/71035380/231619474-b4d33265-5b50-40e3-9d8a-9b31b34a75da.png)

- This allowed for WAN access, so I installed the Wazuh package and deleted it afterwards. 

TA DA! 