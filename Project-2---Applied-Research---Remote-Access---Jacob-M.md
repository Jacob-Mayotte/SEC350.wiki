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

### WireGuard Install: 

Disclaimer: This is where I made my first, "mistake." I decided to host the WireGuard server on Jump, in my brain this approach made the most sense. After hitting a roadblock though when it came to calling on the keys in the configuration file, I became a tiny bit worried. I explored the alternative, deploying the WireGuard server on the edge01-fw. 

