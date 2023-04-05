# Deliverable/End Goal: 

![image](https://user-images.githubusercontent.com/71035380/229892710-318e821b-8e8d-436e-89a2-6cda3989920b.png)
---
## Build Docs :

### Solution Research/Deployed: WireGuard
---
### MGMT02: 
1. I began by ensuring RDP was enabled on the system: 
`Opened Control Panel --> System & Security --> System --> On left hand blade, press, 'Remote Settings'`: 
![image](https://user-images.githubusercontent.com/71035380/229897035-b9a96214-fe28-4e2b-bc45-c98650cd90c4.png)

2. RDP was enabled for mgmt02. 

### WireGuard Install on Jump: 
- Wireguard will be hosted on Jump for this implementation, the server at least. I decided on Jump after finding this article from [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04) | MLA Citation: 
Camisso, Jamon. “How to Set up WireGuard on Ubuntu 20.04.” DigitalOcean, DigitalOcean, 26 Aug. 2021, https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04. 

- `sudo apt install wireguard` \\ done after adding rule 999 to [DMZ-to-WAN](https://github.com/Jacob-Mayotte/SEC350/wiki/Project-2---Applied-Research---Remote-Access---Jacob-M/_edit#edge01-configs)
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
- `vim wgclient.conf` // creates new file in /etc/wireguard/ directory (Like I said for wg0.conf, replace the  PrivateKey w/ the client priv key, and the PublicKey should be the servers public key)

![image](https://user-images.githubusercontent.com/71035380/229989144-510020c3-161c-435e-8ef4-e89ef575e3cb.png)



---
### Edge01 Configs: 

- The following rule was added to the DMZ-to-WAN FW to enable jump internet connectivity, so we can install wireguard: 
```
set firewall name DMZ-to-WAN rule 999 action accept // accept external traffic
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4 // specifies the jump address for rule
```
![image](https://user-images.githubusercontent.com/71035380/229973189-776c2153-e939-4b1f-9f44-9cc7b8314028.png)


Disclaimer: This is where I made my first, "mistake." I decided to host the WireGuard server on Jump, in my brain this approach made the most sense. After hitting a roadblock though when it came to calling on the keys in the configuration file, I became a tiny bit worried. I explored the alternative, deploying the WireGuard server on the edge01-fw. 

