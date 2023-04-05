# Deliverable/End Goal: 

![image](https://user-images.githubusercontent.com/71035380/229892710-318e821b-8e8d-436e-89a2-6cda3989920b.png)
---
# Build Docs :

### Solution Research/Deployed: WireGuard
---
## MGMT02: 
1. I began by ensuring RDP was enabled on the system: 
`Opened Control Panel --> System & Security --> System --> On left hand blade, press, 'Remote Settings'`: 
![image](https://user-images.githubusercontent.com/71035380/229897035-b9a96214-fe28-4e2b-bc45-c98650cd90c4.png)

2. RDP was enabled for mgmt02. 

## WireGuard Server Install on Jump: 
- Wireguard will be hosted on Jump for this implementation, the server at least. I decided on Jump after finding this article from [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04) | MLA Citation: 
Camisso, Jamon. “How to Set up WireGuard on Ubuntu 20.04.” DigitalOcean, DigitalOcean, 26 Aug. 2021, https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04. 

- `sudo apt install wireguard` \\ done after adding rule 999 to [DMZ-to-WAN](https://github.com/Jacob-Mayotte/SEC350/wiki/Project-2:-Applied-Research-Remote-(WireGuard)-Access---Jacob-M#edge01-configs)
- _**Before continuing:**_ `sudo -i` // elevates us to root on jump, necessary for next steps
- `wg genkey | tee /etc/wireguard/private.key | wg pubkey > /etc/wireguard/server_public_key` //  writes the private key to the file "/etc/wireguard/private.key", and writes the corresponding public key to the file "/etc/wireguard/server_public_key".
The next step in the guide asks me to decide between PIv4 or IPv6 peers. I went with IPv4 addressing block because our network is utilizing IPv4 strictly as of now. I will use the: 192.168.0.0 to 192.168.255.255 (192.168/16 prefix). 192.168.0.1 will be my servers IP. 
- `sudo nano /etc/wireguard/wg0.conf` // creates a WireGuard configuration file (replace PrivateKey with server private key, replace PublicKey with clients publickey) // The screenshot below was my first attempt at this but I changed it

![image](https://user-images.githubusercontent.com/71035380/229983863-063358b2-4153-4202-98c5-0ae1a8ce1882.png)

- Source: [Config File](https://blog.francium.tech/wireguard-vpn-server-and-client-configuration-abe8a18e8192) [Config File Src #2](https://www.procustodibus.com/blog/2021/01/wireguard-endpoints-and-ip-addresses/)

- After reviewing the [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04#step-5-configuring-the-wireguard-server-s-firewall) source I realized that the PreUp, and PostDown must be included in this confgiuration file (Changes highlighted): 

![image](https://user-images.githubusercontent.com/71035380/229985900-44b136d3-416e-422c-ab5b-66bb37f9e066.png)

- Changes explained: 
- `PreUp = sysctl -w net.ipv4.ip_forward=1`// enables IP forwarding on the server, which allows packets to be forwarded between different networks.
- `PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389` // sets up a destination NAT rule that forwards incoming TCP traffic on port 3389 (RDP) from the VPN client to the target machine's IP address (172.16.200.11) and port number (also 3389).
- `PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389` // removes the PREROUTING NAT rule after the VPN connection is terminated.
- `PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE` //  sets up a source NAT rule that masquerades the VPN client's IP address with the VPN server's IP address (192.168.0.1) when traffic is forwarded from the VPN server to the target machine
- `PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE` // removes the POSTROUTING NAT rule after the VPN connection is terminated.
---
- Now time to create the client configuration file (/etc/wireguard/). Source: [ClientConfiguration](https://blog.francium.tech/wireguard-vpn-server-and-client-configuration-abe8a18e8192)
- `vim client.conf` // creates new file in /etc/wireguard/ directory (Like I said for wg0.conf, replace the  PrivateKey w/ the client priv key, and the PublicKey should be the servers public key)

![image](https://user-images.githubusercontent.com/71035380/230171612-c2c64e36-90bf-4e66-b1c9-611ef69448b9.png)

- NOTE ON KEYS: It is really easy to mistype when typing these keys out by hand, to work around this I started an SSH session from mgmt and jump. I copied the keys in the session and just pasted them in the appropriate place in the configuration files. 

- Now we must send this client configuration file to traveler (our remote client). Before doing this though we must account for the services added to our network by adding rules to [Edge01 Configs PT2](https://github.com/Jacob-Mayotte/SEC350/wiki/Project-2:-Applied-Research-Remote-(WireGuard)-Access---Jacob-M#edge01-configs-pt2-), [Edge01 Configs PT3 ](https://github.com/Jacob-Mayotte/SEC350/wiki/Project-2:-Applied-Research-Remote-(WireGuard)-Access---Jacob-M#edge01-configs-pt3) and [FW-MGMT](https://github.com/Jacob-Mayotte/SEC350/wiki/Project-2:-Applied-Research-Remote-(WireGuard)-Access---Jacob-M#fw-mgmt-additions). After changes are applied always remember to, `commit` & `save`
--- 
## Traveler Configuration (client): 
- To transfer the client.conf file from jump to traveler, I first copied the contents of client.conf from jump. Performed  by starting an SSH session from mgmt02-->jump. I copied the contents of the wgclient.conf file on jump into a empty new file on mgmt02, then emailed it from there to myself. I opened the file on my email from traveler and downloaded wgclient.conf there. 
- Directly from: [Wireguard Windows Install](https://www.wireguard.com/install/) I pressed, 'Download Windows Installer' once finished, I pressed 'import Tunnel(s) From File' --> Pressed the wgclient.conf file, then the tunnel appeared: 

![image](https://user-images.githubusercontent.com/71035380/230192358-1334f99f-9ca3-48bb-a724-5bcc8ed7c4f5.png)

- I pressed activate which resulted in the above^
- Now this is where things went south for me (Screenshot of WireGuard Logs): 

![image](https://user-images.githubusercontent.com/71035380/230139299-3f88f49c-0e8d-4124-98df-7a3e45c7a1b1.png)

- I ensured that my keys were correct as that is easily the most probable configuration to be mistyped. They were actually okay, so I began to investigate my firewall sense the handshake is failing. I looked back at the error I was receiving from Windows: 

![image](https://user-images.githubusercontent.com/71035380/230139717-e6b68161-b03b-49ad-b5aa-268be1354711.png)

- Now I know that RDP is enabled on mgmt02, the PC is on, which leaves the only other place to troubleshoot: the firewall. I went and looked at the Network address translations rules that we have configured onto our environment, because I know that the WireGuard port is 51820, after looking at the following screenshot it became clear that I was missing a rule for the recent WireGuard implementation. 

![image](https://user-images.githubusercontent.com/71035380/230140498-1d52ed31-2cb9-4ec9-919e-fce883764cd5.png)

- I configured the following rule [Edge01 Configs PT4](https://github.com/Jacob-Mayotte/SEC350/wiki/Project-2:-Applied-Research-Remote-(WireGuard)-Access---Jacob-M#edge01-configs-pt4): 

![image](https://user-images.githubusercontent.com/71035380/230142361-4f5d2609-5cc9-4f18-8d7f-02967e838a52.png)

- Even after doing these troubleshooting steps I could not solve the issue. I have reviewed fw rules, ensured service was running, quarruple checked the keys. A bit stumped here: 

![image](https://user-images.githubusercontent.com/71035380/230193007-f0bd5e3a-1837-45e0-bea1-6c689cd61320.png)

---
## Edge01 Configs: 

- The following rule was added to the DMZ-to-WAN FW to open jump's address to external internet connectivity, so we can install wireguard: 
```
set firewall name DMZ-to-WAN rule 999 action accept // accept external traffic
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4 // specifies the jump address for rule
```
![image](https://user-images.githubusercontent.com/71035380/229973189-776c2153-e939-4b1f-9f44-9cc7b8314028.png)
---

### Edge01 Configs PT2 : 
- The following command that I created allows for RDP traffic from Jump --> mgmt02 on port 3389, which is where RDP traffic is sent.
```
set firewall name DMZ-to-LAN rule 20 action 'accept' // packets that match this rule will be allowed to pass through the firewall
set firewall name DMZ-to-LAN rule 20 description 'Jump RDP-->mgmt02' // description of rule
set firewall name DMZ-to-LAN rule 20 destination address '172.16.200.11' //  sets the destination IP address for the firewall rule to 172.16.200.11 
set firewall name DMZ-to-LAN rule 20 destination port '3389' //  sets the destination port for the firewall rule to 3389 (port for RDP traf.)
set firewall name DMZ-to-LAN rule 20 protocol 'tcp' //  sets the protocol for the firewall rule to TCP (protocol for RDP traf.)
set firewall name DMZ-to-LAN rule 20 source address '172.16.50.4' // sets source IP address to 172.16.50.4 
```
![image](https://user-images.githubusercontent.com/71035380/229996850-5fe1e18d-f7a8-4e33-97e1-c3525197d2ec.png)
---
### Edge01 Configs PT3: 
- After looking at other firewall rules, I was able to create a firewall rule that will allow for UDP traffic from the WAN to JUMP on port 51820 (where WireGuard is running).
```
set firewall name WAN-to-DMZ rule 30 action 'accept' // packets that match this rule will be allowed to pass through the firewall
set firewall name WAN-to-DMZ rule 30 description "Allow for WG from WAN to Jump VM"
set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4 // sets the destination IP address for the firewall rule to 172.16.50.4
set firewall name WAN-to-DMZ rule 30 destination port '51820' // sets the destination port for the firewall rule to 51820 (default port used by WireGuard for UDP traffic)
set firewall name WAN-to-DMZ rule 30 protocol 'udp' // sets the protocol for the firewall rule to UDP
```
![image](https://user-images.githubusercontent.com/71035380/230000138-e00974f0-4929-4c5d-8328-095d45679973.png)
---
### Edge01 Configs PT4: 
- After looking at other firewall rules, I was able to create a firewall rule that  configures port forwarding for the Wireguard port (UDP 51820) on the jump server. It tells the firewall to forward any incoming traffic on port 51820 from the WAN interface (eth0) to the IP address of the jump server (172.16.50.4) on the same port.
```
set nat destination rule 30 destination port 51820 //  sets the destination port of the NAT rule to 51820
set nat destination rule 30 inbound-interface eth0 // sets the inbound interface of the NAT rule to eth0
set nat destination rule 30 protocol udp // sets the protocol of the NAT rule to UDP
set nat destination rule 30 translation address 172.16.50.4 //  sets the destination IP address of the translated traffic to 172.16.50.4
set nat destination rule 30 translation port 51820 // sets the destination port of the translated traffic to 51820
set nat destination rule 30 description 'WG-->Jump'// set description of rule so we know what is goin on!
```
![image](https://user-images.githubusercontent.com/71035380/230142133-bc14fd48-7fa9-4e13-8e90-53335f50c7a8.png)
---
## FW-MGMT Additions: 
- After looking at rule 15, my ssh rule, the following rule was added to the LAN-to-MGMT FW to allow RDP traffic from Jump to the MGMT segment: 
```
set firewall name LAN-to-MGMT rule 40 action accept 
set firewall name LAN-to-MGMT rule 40 description 'LAN RDP-->mgmt02' 
set firewall name LAN-to-MGMT rule 40 destination address '172.16.200.11' // mgmt02 system is dest. 
set firewall name LAN-to-MGMT rule 40 destination port '3389' // protocol used for RDP traffic 
set firewall name LAN-to-MGMT rule 40 protocol 'tcp'
set firewall name LAN-to-MGMT rule 40 source address '172.16.50.4' // wireguard server on DMZ
```
![image](https://user-images.githubusercontent.com/71035380/230005275-b2a39eff-ff6f-4638-a449-8c4c2a72498b.png)
---