This page is for VYOS commands. 
## Key Notes: 
- Workflow to apply settings: Configure, [command], commit, save, exit
- (Pulled from Lab 1.1): "VyOS configuration is very similar to Cisco. Changes are made to the running configuration by entering “configure” mode. These changes are applied to the running configuration via “commit”. The changes persist after reload only if you “save” them. You leave configuration mode via the “exit” command."
- Ever in doubt - restart machine
## Initial Setup (Physical): 
- We must add 2 adapters to our VM image since 3 Adapters are needed. To do this we can select edit settings on the machine and press 'Add New Device' to select 'network adapter'. Do this twice, one adapter for DMZ network, one for WAN, and use the preexisting one for LAN. 
- Adjusted network adapters in the machine's settings to meet lab criteria. Network Adapter 1: SEC350-01-WAN. Network Adapter 2: SEC350-01-DMZ-Jacob Network Adapter 3: SEC350-01-LAN-Jacob
- Power on the machine and move to the next step
- Set the hostname: 'configure', 'set system host-name [insert new-hostname]', commit, save
- restart the machine
## Configuring Interfaces: 
- Check interfaces with: 'show interfaces'
- If wanting to delete interfaces run: 'delete interfaces ethernet eth{} address dhcp'
- I then set descriptions for each interface before assigning IP's: 'configure set interfaces ethernet eth0 description [description to be set]'
- followed by 'commit' 'save' 'exit'
- I then added IP's to each individual interface with the following command: 'set interfaces ethernet ethX address IPADDRESS/MASK'
- I then set the default gateway/dns server to the SEC350-Gateway Firewall on the machine by running: 'set protocols static route 0.0.0.0/0 next-hop 10.0.17.2' followed by the cmd: 'set system name-server 10.0.17.2' followed by commit and save.
## NAT + DNS Forwarding: 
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

Step 5: Configuring fw01 for DNS forwarding

- Tell fw01 to forward DNS requests from the DMZ interface:
- 'set service dns forwarding listen-address 172.16.50.2'
- 'set service dns forwarding allow-from 172.16.50.0/29'
- 'set service dns forwarding system'
- 'commit'
- 'save'
- Once finished we should be able to navigate to web01 and ping google.com without dropping any packets