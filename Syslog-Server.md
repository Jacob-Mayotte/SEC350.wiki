This page is for syslog configurations:

## Syslog Install on log01: 
- On CentOS-based systems use 'sudo yum install rsyslog'
- Respond with 'yes' to complete install
- After installing the syslog service (or any service) run: 
- use the command "systemctl restart rsyslog"
- Enable it with: 'systemctl enable [service name]'

## Firewall Rules on log01: 
- For the Syslog communication to actually take place we must open port 514 for both UDP and TCP: 
- To open a port for UDP run:  firewall-cmd --permanent --add-port=514/udp
- To open a port for TCP run:  firewall-cmd --permanent --add-port=514/tcp
- Now reload the firewall with: ''sudo firewall-cmd --reload'
- To verify that the ports were added to open ports run: 'sudo firewall-cmd --list-all'

## Syslog Configurations on log01: 
- Note the syslog configuration file location: '/etc/rsyslog.conf'
- We must enter this file to allow for reception over ports 514 tcp & udp so run: 'sudo vi /etc/rsyslog.conf' 
- Once in the file enter insert mode by pressing, 'I'. Then navigate to the area in the file: 
![image](https://user-images.githubusercontent.com/71035380/214749606-b7aafd39-3aa1-4161-83db-d9aa2e0fb321.png)
- The lines that are highlighted will be commented on, uncomment them. 
- After altering the configuration file the service must be restarted for the changes to take effect, do this by running: 'sudo systemctl restart rsyslog'
- To check if there are listening ports/the changes we just made applied run: 'netstat -tupan | grep 514'
- Output should display TCP, TCP6, UDP, and UDP6 all with port 514 enabled


## Syslog Client configurations (Web01 in this case): 
- install the rsyslog service, enable, restart
- Create a file with: 'sudo vi /etc/rsyslog.d/sec350.conf' // creates new config file named sec350
- In the file insert the following line: 'user.notice @172.16.50.5'
- FROM LAB ITSELF:  the line in sec350.conf means: user=syslog facility, notice=syslog priority, @=UDP, @@ means TCP, so we are only going to send UDP, 172.16.50.5=Remote Syslog Server
- Now make sure to restart the service on web01
- Time to test! From Web01 we can send the following message to the server(log01) by running: 'logger -t test TESTFROMWEB01TOLOG01' TESTFROMWEB01TOLOG01 = the message that should be seen in the logs
- To view the logs go to the host machine (log01) and run: 'tail -f /var/log/messages'