## MGMT01 Config
***
- Put the network adapter on my lan via edit settings for the machine
- To assign an IP I used nmtui, my final conf: 

![image](https://user-images.githubusercontent.com/71035380/216185769-a9cd7002-d04e-492d-b410-97a392268e59.png)

- I changed the default password with `passwd`
- Added a new user with the following commands: 
- `sudo adduser jacob`// creates user jacob
- `sudo usermod -aG sudo jacob` // adds jacob to sudo group

