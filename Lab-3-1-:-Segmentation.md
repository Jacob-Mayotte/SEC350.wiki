## Configuring wks01
*** 
- First thing I did was edit network adapters on the VM and made sure the machine was on the LAN adapter
- To change the hostname of the system, I went to System, then in the about section, I scrolled until I found, 'Rename this PC' I pressed this button and typed in: wks01-jacob. Once the new hostname was set I had to restart my machine for changes to apply. 
- To configure the network address I Right Clicked the network adapter button in the bottom right of the machine and then pressed: 'Changed adapter options'. Once here, I saw the Ethernet0 network connection. I right-clicked the connection and selected properties. My final networkk addressing configuration: 

![image](https://user-images.githubusercontent.com/71035380/216375027-afdd219c-b2e8-4fa1-95fe-77c5358d0266.png)

- Creating a named admin user: Search on windows, 'lusrmgr.msc', then select users, right-click, and create a new user. Fill out the fields needed, then add the new user to the group, 'administrators.' 
- I switched accounts to my new named user and did the ping, hostname and whoami cmd
- I then tried to navigate (from wks01) to my DMZ based webserver hosted by web01. I could not connect, so I went to web01-jacob and checked to see if httpd was running. It was not so I restarted the service, which allowed me to connect to the webserver from wks01 google.  

## 