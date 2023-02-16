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
- `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"` // outputs the entire configuration of our VYOS machine

FW01 Config: 
* > set firewall name LAN-to-MGMT default-action 'drop'
* > set firewall name LAN-to-MGMT enable-default-log
* > set firewall name LAN-to-MGMT rule 1 action 'accept'
* > set firewall name LAN-to-MGMT rule 1 state established 'enable'
* > set firewall name LAN-to-MGMT rule 10 action 'accept'
* > set firewall name LAN-to-MGMT rule 10 description 'wazuh agent traffic to wazuh'
* > set firewall name LAN-to-MGMT rule 10 destination address '172.16.200.10'
* > set firewall name LAN-to-MGMT rule 10 destination port '1514,1515'
* > set firewall name LAN-to-MGMT rule 10 protocol 'tcp'
* > set firewall name LAN-to-MGMT rule 20 action 'accept'
* > set firewall name LAN-to-MGMT rule 20 description 'MGMT01 tls to wazuh'
* > set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.10'
* > set firewall name LAN-to-MGMT rule 20 destination port '443'
* > set firewall name LAN-to-MGMT rule 20 protocol 'tcp'
* > set firewall name LAN-to-MGMT rule 30 action 'accept'
* > set firewall name LAN-to-MGMT rule 30 description 'MGMT01 ssh to wazuh'
* > set firewall name LAN-to-MGMT rule 30 destination address '172.16.200.10'
* > set firewall name LAN-to-MGMT rule 30 destination port '22'
* > set firewall name LAN-to-MGMT rule 30 protocol 'tcp'
* > set firewall name MGMT-to-LAN default-action 'drop'
* > set firewall name MGMT-to-LAN description 'MGMT access to LAN'
* > set firewall name MGMT-to-LAN enable-default-log
* > set firewall name MGMT-to-LAN rule 1 action 'accept'
* > set firewall name MGMT-to-LAN rule 1 state established 'enable'
* > set firewall name MGMT-to-LAN rule 10 action 'accept'
* > set firewall name MGMT-to-LAN rule 10 description 'MGMT access to DMZ'
* > set firewall name MGMT-to-LAN rule 10 destination address '172.16.50.0/29'
* > set firewall name MGMT-to-LAN rule 20 action 'accept'
* > set firewall name MGMT-to-LAN rule 20 description 'MGMT access to LAN'
* > set firewall name MGMT-to-LAN rule 20 destination address '172.16.150.0/24'
* > set interfaces ethernet eth0 address '172.16.150.3/24'
* > set interfaces ethernet eth0 description 'SEC350-LAN'
* > set interfaces ethernet eth1 address '172.16.200.2/28'
* > set interfaces ethernet eth1 description 'SEC350-MGMT'
* > set protocols rip interface eth0
* > set protocols rip network '172.16.200.0/28'
* > set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
* > set service dns forwarding allow-from '172.16.200.0/28'
* > set service dns forwarding listen-address '172.16.200.2'
* > set service dns forwarding system
* > set service ssh listen-address '0.0.0.0'
* > set system host-name 'fw-mgmt-jacob'
* > set system name-server '172.16.150.2'
* > set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'
* > set zone-policy zone LAN interface 'eth0'
* > set zone-policy zone MGMT from LAN firewall name 'LAN-to-MGMT'
* > set zone-policy zone MGMT interface 'eth1'

FW-MGMT Config: 
* > set firewall name DMZ-to-LAN default-action 'drop'
* > set firewall name DMZ-to-LAN enable-default-log
* > set firewall name DMZ-to-LAN rule 1 action 'accept'
* > set firewall name DMZ-to-LAN rule 1 state established 'enable'
* > set firewall name DMZ-to-LAN rule 10 action 'accept'
* > set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications with wazuh server'
* > set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
* > set firewall name DMZ-to-LAN rule 10 destination port '1514-1515'
* > set firewall name DMZ-to-LAN rule 10 protocol 'tcp'
* > set firewall name DMZ-to-WAN default-action 'drop'
* > set firewall name DMZ-to-WAN enable-default-log
* > set firewall name DMZ-to-WAN rule 1 action 'accept'
* > set firewall name DMZ-to-WAN rule 1 state established 'enable'
* > set firewall name LAN-to-DMZ default-action 'drop'
* > set firewall name LAN-to-DMZ enable-default-log
* > set firewall name LAN-to-DMZ rule 1 action 'accept'
* > set firewall name LAN-to-DMZ rule 1 state established 'enable'
* > set firewall name LAN-to-DMZ rule 10 action 'accept'
* > set firewall name LAN-to-DMZ rule 10 description 'Allow HTTP from LAN to web01'
* > set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
* > set firewall name LAN-to-DMZ rule 10 destination port '80'
* > set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
* > set firewall name LAN-to-DMZ rule 20 action 'accept'
* > set firewall name LAN-to-DMZ rule 20 description 'ssh from mgmt01 to DMZ'
* > set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
* > set firewall name LAN-to-DMZ rule 20 destination port '22'
* > set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
* > set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
* > set firewall name LAN-to-WAN default-action 'drop'
* > set firewall name LAN-to-WAN enable-default-log
* > set firewall name LAN-to-WAN rule 1 action 'accept'
* > set firewall name WAN-to-DMZ default-action 'drop'
* > set firewall name WAN-to-DMZ enable-default-log
* > set firewall name WAN-to-DMZ rule 10 action 'accept'
* > set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
* > set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
* > set firewall name WAN-to-DMZ rule 10 destination port '80'
* > set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
* > set firewall name WAN-to-LAN default-action 'drop'
* > set firewall name WAN-to-LAN enable-default-log
* > set firewall name WAN-to-LAN rule 1 action 'accept'
* > set firewall name WAN-to-LAN rule 1 state established 'enable'
* > set interfaces ethernet eth0 address '10.0.17.116/24'
* > set interfaces ethernet eth0 description 'SEC350-WAN'
* > set interfaces ethernet eth1 address '172.16.50.2/29'
* > set interfaces ethernet eth1 description 'JACOB-DMZ'
* > set interfaces ethernet eth2 address '172.16.150.2/24'
* > set interfaces ethernet eth2 description 'JACOB-LAN'
* > set nat source rule 10 description 'NAT FROM DMZ TO WAN'
* > set nat source rule 10 outbound-interface 'eth0'
* > set nat source rule 10 source address '172.16.50.0/29'
* > set nat source rule 10 translation address 'masquerade'
* > set nat source rule 20 description 'NAT FROM LAN TO WAN'
* > set nat source rule 20 outbound-interface 'eth0'
* > set nat source rule 20 source address '172.16.150.0/24'
* > set nat source rule 20 translation address 'masquerade'
* > set nat source rule 30 description 'NAT FROM MGMT to WAN'
* > set nat source rule 30 outbound-interface 'eth0'
* > set nat source rule 30 source address '172.16.200.0/28'
* > set nat source rule 30 translation address 'masquerade'
* > set protocols rip interface eth2
* > set protocols rip network '172.16.50.0/29'
* > set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* > set service dns forwarding allow-from '172.16.50.0/29'
* > set service dns forwarding allow-from '172.16.150.0/24'
* > set service dns forwarding listen-address '172.16.50.2'
* > set service dns forwarding listen-address '172.16.150.2'
* > set service dns forwarding system
* > set service ssh listen-address '0.0.0.0'
* > set system host-name 'fw01-jacob'
* > set system name-server '10.0.17.2'
* > set system syslog host 172.16.50.5 facility authpriv level 'info'
* > set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
* > set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
* > set zone-policy zone DMZ interface 'eth1'
* > set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
* > set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
* > set zone-policy zone LAN interface 'eth2'
* > set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
* > set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
* > set zone-policy zone WAN interface 'eth0'
***
## Resources / Helpful Commands: 
- [Firewall Commands](https://docs.vyos.io/en/equuleus/configuration/firewall/index.html)
- Always, **ALWAYS**, _ALWAYS_ `commit` then `save` after changes are made on vyos.
- `show firewall name {network}` // for network use names like: LAN-to-MGMT
- `show zone` // Will show all of the zones and the configurations that are applied to them. 

