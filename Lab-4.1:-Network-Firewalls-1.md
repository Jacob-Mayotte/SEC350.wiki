***
## Tech Journal Entry for Lab 4.1: Network Firewalls 1 
***
## Intro: 
 In the Network Firewalls lab I shut down all network traffic to implement firewall configurations. From FW01 and FW-Mgmt, I configured a variety of firewall zones and rules that are managing traffic between the LAN, DMZ, WAN, and MGMT networks.  
***
## Configuring RIP: 
- `set protocols rip interface {adapter}` // set rip to a network interface/adapter
- `set protocols rip network {network}/{CIDR notation}>` / set rip to a network address
- `commit` then `save` // Don't forget to do this before exiting configuration mode!
Example of RIP config with random address:
- `configure`
- `set protocols rip interface eth0`
- `set protocols rip network '10.0.0.8/24'`
- `commit`
- `save`
***
## Firewall Zones Creation:
Creating firewall zones enable the ability to pair firewall rules into specific segments/zones.
- `set zone-policy zone {NETWORK-NAME} interface {adapter}` // Assign zone to adapter
Example config: 
- `set zone-policy zone WAN interface eth0`
- `set zone-policy zone DMZ interface eth1`
- `set zone-policy zone LAN interface eth2`
Following two commands were used to set a firewall zone to and from:
- `set zone-policy zone {NETWORK-NAME} from {NETWORK-NAME-2} firewall name {NETWORK-NAME}-to-{NETWORK-NAME-2}`
- `set zone-policy zone {NETWORK-NAME} interface {adapter}` 
Example config: 
- `set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'`
- `set zone-policy zone WAN interface 'eth0'`
***
## Firewall Rule Creation:
Default rules:
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> default-action 'drop'`  // sets the firewall to drop everything
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> enable-default-log` // enables logging if the firewall rules are violated
We will reserve rule 1 for two conditions.  The first is to allow established connections back out again, the second would be to have an open rule where all connections are allowed:
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 1 action 'accept'`
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 1 state established 'enable'`

Making a new rule:
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 action 'accept'`
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 description 'wazuh agent communications with wazuh'`
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 destination address '172.16.200.10'`
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 destination port '1514-1515'`
- `set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 protocol 'tcp'`
***
## Debugging Firewall Blocks:
Once logging is configured on the firewall we will be able to view the FW logs. This will be helpful in troubleshooting/debugging
- `tail -f /var/log/messages`
- `cat /var/log/messages|grep 1515 | head -1` // Used this cmd in the lab. Note the usage of grep/|
*** 
## Vyos Configurations: 
Ensure that you are on the correct firewall making the appropriate configs. 

FW01: 

***
## Resources / Helpful Commands: 
- [Firewall Commands](https://docs.vyos.io/en/equuleus/configuration/firewall/index.html)
- Always, **ALWAYS**, _ALWAYS_ `commit` then `save` after changes are made on vyos.
- `show firewall name {network}` // for network use names like: LAN-to-MGMT
- `show zone` // Will show all of the zones and the configurations that are applied to them. 

