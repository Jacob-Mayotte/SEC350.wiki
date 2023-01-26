Page for time settings for various operating system logs: 

### Ubuntu:
- On Ubuntu machine navigate to the following file location: /etc/rsyslog.conf 
- So: 'sudo vim /etc/rsyslog.conf'
- Inside the file, navigate to the line that states: '$ActionFileDefaultTemplate RSYSLOg_TraditionalFileFormat'
- Once on that line, comment it out so it looks like: '#$ActionFileDefaultTemplate RSYSLOg_TraditionalFileFormat'
- Now restart rsyslog: 'sudo systemctl restart rsyslog.service'
- Time to check our work with the following test: 
- On RW01 run: 'date' to receive the date
- Next run the command that will send a test log: 'logger -t test whattimeisit'
- After run: 'sudo cat /var/log/syslog | grep whattimeisit' the response from the console should consist of logs with an extended timestamp. For example: 

![image](https://user-images.githubusercontent.com/71035380/214893163-386b44a0-0308-4dfa-858a-5add82861973.png)

### Rocky Linux:
- Run: 'date' to receive the date
- To send a test log: 'logger -t test whattimeisit'
- Run the following command to see what the timestamp looks like currently: 'sudo cat /var/log/messages | grep whattimeisit'
- We should see the logs we had just set with the logger cmd.
- Take note of the syslog configuration file location: /etc/rsyslog.conf
- Edit that config file with: 'sudo vim /etc/rsyslog.conf'
- Comment out the line under the "Use Default timestamp format" that says: 'module(load="builtin:omfile" Template="RSYSLOG_TRADITIONALFILEFORMAT")'
- Once commented out save the file then restart rsyslog with: 'sudo systemctl restart rsyslog.service'
- Run the following command to see if the timestamp has changed: 'sudo cat /var/log/messages | grep whattimeisit'
- Expected results should look like: 

![image](https://user-images.githubusercontent.com/71035380/214896940-3d068498-a86f-4161-ab21-506f4b3c8336.png)

