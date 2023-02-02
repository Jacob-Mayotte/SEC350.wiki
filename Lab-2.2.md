## mgmt01 Config
***
- Put the network adapter on my lan via edit settings for the machine
- To assign an IP I used nmtui, my final conf: 

![image](https://user-images.githubusercontent.com/71035380/216185769-a9cd7002-d04e-492d-b410-97a392268e59.png)

- I changed the default password with `passwd`
- Added a new user with the following commands: 
- `sudo adduser jacob`// creates user jacob
- `sudo usermod -aG sudo jacob` // adds jacob to sudo group
- Set a new hostname with: 'sudo hostnamectl set-hostname mgmt01-jacob'
- I restarted the machine and made sure changes applied
*** 
## NAT Source Rules for MGMT01: 
- Navigated to fw01 
- I needed to create a new source rule for the LAN, did this with the following: 
- `set nat source rule 20 description "NAT FROM LAN TO WAN"`
- `set nat source rule 20 outbound-interface eth0`
- `set nat source rule 20 source address 172.16.150.0/24`
- `set nat source rule 20 translation address masquerade`
- `commit`
- `save`
*** 
## DNS Forwarding entry: 
- Still on fw01
- Needed to add a DNS forwarding entry so I ran the following: 
- `set service dns forwarding listen-address 172.16.150.2`
- `set service dns forwarding allow-from 172.16.150.0/24`
- `set service dns forwarding system`
- `commit`
- `save`
***
## Next I needed to install Chrome Remote Desktop: 
- Followed the tutorial provided:
[Tutorial](https://drive.google.com/file/d/1PtIapEh_NQN79-nPWrBeVWiTEv5u3tuQ/view?usp=sharing)
- Once configured, I returned to my host machine and opened the remote chrome desktop extension. I then was able to open mgmt01, and ssh into log01. 
- To ssh I ran `ssh jacob@172.16.50.5`
*** 
## SSH-Key-Based-Authentication Configuration
- I configured ssh key-based authentication from mgmt01 to log01. I used [Setup-ssh-keys] (https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-20-04)
- On Log01 (The machine I want to ssh into), I ran, `ssh-keygen` // this will create a public and private rsa key pair.
- For passwordless login, make sure to not enter any passphrase. 
- I then ran, `ssh-copy-id jacob@172.16.150.10` // this copies the appropriate key to mgmt01-jacob
- I exited log01-jacob and navigated to mgmt01-jacob. 
- From mgmt01 I ran,  `ssh-keygen` // once again created keys this time for mgmt01
- Then I copied the mgmt01 keys to log01 with: `ssh-copy-id jacob@172.16.50.5`
- I responded to the prompts, mainly by pressing enter, once finished I just simply ssh'd into log01 from mgmt01 without a password. 
*** 
## log01: Log Organization
- First I went back to the rsyslog conf file with: `sudo vi /etc/rsyslog.conf`
- I re-commented the following lines (The lines that are highlighted blue), then saved the file: 

![image](https://user-images.githubusercontent.com/71035380/216196785-9e39041c-1a14-45b6-a051-a31bcadeb4e5.png)

- Custom rsyslog drop in file with the following link: [LinkToFile](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf)
- Since RCD was configured, I ssh'd into log01 from mgmt01 via rcd
- I ran: `sudo yum install wget` // installs the wget tool
- Once on log01 I ran: `sudo -i` //elevate permissions
- Then I switched to the rsyslog directory with: `cd /etc/rsyslog.d/` 
- Then I ran a wget for the file from that directory.  The command: `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`
- The file was downloaded. FROM THE LAB DIRECTLY: "This configuration file will dynamically create and name files based upon hostname, date and process name. Input over udp 514 is associated with the RemoteDevice ruleset which in turn uses the dynamic template configuration called “DynFile”. (Paden)"
- I restarted log01 to ensure changes were applied, then ran the logging test. Logging test was defined in lab.
- Logs will now look like: 

![image](https://user-images.githubusercontent.com/71035380/216200596-b792bbc7-5d93-4000-9114-92377a53a087.png)

***
## web01: Logging Authorization Events 
- Via RCD, I ssh'd into web01-jacob. I ran: `sudo vi /etc/rsyslog.d/sec350.conf`
- I added 'authpriv.* @172.16.50.5', and the ending file looked like this: 
![image](https://user-images.githubusercontent.com/71035380/216201886-af8827e5-1746-40fa-80c6-2021b49b39b4.png)
- After making these changes, I made sure to restart the rsyslog service on web01: `sudo systemctl restart rsyslog.service`
- This was done so that authentication events are forwarded to our log server (log01-jacob).  
*** 
## rw01->ssh->web01
![image](https://user-images.githubusercontent.com/71035380/216205053-0ed91342-4617-4608-9122-e315dd4d0756.png)

*** 
## fw01: Logging Authorization Events
- Changed password. Documentation is included: [how-to-change-vyos-root-users-password](https://github.com/Jacob-Mayotte/SEC350/wiki/Lab-2.2#how-to-change-vyos-root-users-password)
- Once the password was changed I ssh'd into fw01 via mgmt01 RCD: `ssh vyos@10.0.17.116` with my new password!
- In config mode I ran: `set system syslog host 172.16.50.5 facility authpriv level info` / sets the logs database for fw01 on log01, specifies authprivlogs 
- Then, commit and save. 
- Once changed were made I exited out of vyos until completely logged out. I then ssh'd into the fw01-jacob box and purposefully failed logins by altering the username in the ssh command. 
- Then I navigated to log01, and ran, `tree .` // provides a hierarchical perspective on files 
- I was able to see the many different logs from different machines that log01 was housing from this perspective: 

![image](https://user-images.githubusercontent.com/71035380/216211070-37cfaee5-7688-4d80-bfe3-2b55fc821265.png)

- If I want to see the logs I just have to run a cat command to view the logs.

## How to change vyos' root users password:
- First thing I did was changed the fw01-jacob root password. I learned how to do this with [Change VYOS Password](https://support.vyos.io/en/kb/articles/set-change-the-password-of-a-user)

- I set the new password with: `set system login user [username] authentication plaintext-password [password_to_be_set]`
- Followed by a commit, and save. I logged out and logged back in with my new password to ensure that the changes were applied. 

*** 
## Key takeaways: 
- If we make changes to a service make sure to restart the service. 
- At first, I was stuck on the NAT Source Rules and DNS forwarding. I was confused on which addresses I needed to use. To workaround this though I looked at my technical drawing which made me realize what addresses needed to be added to the firewall. 
- Chrome remote desktop is very useful. 
- The root user on vyos is not named: root. Instead it is vyos. Stop trying to log in with root jacob. 