Page for time settings for various operating system logs: 

### Ubuntu:
- On Ubuntu machine navigate to the following file location: /etc/rsyslog.conf 
- So: 'sudo vim /etc/rsyslog.conf'
- Inside the file, navigate to the line that states: '$ActionFileDefaultTemplate RSYSLOg_TraditionalFileFormat'
- Once on that line, comment it out so it looks like: '#$ActionFileDefaultTemplate RSYSLOg_TraditionalFileFormat'
- Now restart rsyslog: 'sudo systemctl restart rsyslog.service'
- Time to check our work with the following test: 
- On RW01 run: 'date' to receive the date
- Next run the command that will send a test log: 'logger-t test whattimeisit'
- After run: 'sudo cat /var/log/syslog | grep whattimeisit' the response from the console should consist of logs with an extended timestamp. For example: 

![image](https://user-images.githubusercontent.com/71035380/214893163-386b44a0-0308-4dfa-858a-5add82861973.png)

### Rocky Linux:
