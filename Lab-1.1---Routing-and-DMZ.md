Step 1: Logged into VCenter via HTML5 client. I made sure that I had the machines that I was expecting. I opened the settings for rw01, and made sure the Network Adapter 1 = SEC350-WAN. I powered on the machine, opened the terminal and began configurations: 
Secure your champuser default account by changing the password:'passwd'
Add a new sudo user called yourname: 'sudo adduser jacob'
Set your hostname: 'sudo hostnamectl set-hostname rw01-jacob'
Make sure you have a static ip that matches the one in the IP assignments spreadsheet: ''

