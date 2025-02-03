# Configuring MGMT01

 - First things first I needed to set up mgmt01
 - I needed to make sure it was on my LAN before booting up
 - After it was connected I could start up the machine to configure it

***

 - I needed to first make a sudo user and set a password for myself... commands for this can be found in the earlier labs when setting up other xubuntu machines.
 - To configure the network I went into the network settings in the top right corner and set the IP, Mask, and Gateway (can also see how to do this in prior labs).
 - I also had to rename the machine to mgmt01-hadley

***

 - once basic configuration was done I could move on to configuring fw01 so that my mgmt01 system could access the internet
 - I went into my fw01 machine for this...

***

 - In my fw01 machine I logged into vyos
 - From here I entered the configuration terminal with the command **configure** and typed the following commands:

**set nat source rule 20 description "NAT from LAN to WAN"**

**set nat source rule 20 outbound-interface eth0**

**set nat source rule 20 source address 172.16.150.0/24**

**set nat source rule 20 translation address masquerade**

**set service dns forwarding listen-address 172.16.150.2**

**set service dns forwarding allow-from 172.16.150.0/24**

**commit**

**save**

***

 - After doing all these commands I just rebooted my systems and was able to ping 8.8.8.8 on my mgmt01 system

***

# Chrome Remote Desktop

*This part gave me a little trouble because I couldn't understand it at first*

 - When opening up Chromes Remote Desktop, it prompts for a .deb install (which is the correct installation for this)
 - Download the installation and go into the folder location
 - From here, right click and open terminal so youre in the downloads directory
 - Then, run these commands:

**sudo dpkg -i chrome-remote-desktop_current_amd64.deb**

 - An error might result and prompt you to run the following:

**sudo apt --fix-broken install**

 - Then it should work!

***

 - Then set up a remote desktop and log into it on your personal computers chrome
 - It should look like this!

![image](https://github.com/user-attachments/assets/df5acba0-2e03-408d-9300-7ac12881b117)

***

# Log Organization

 - To start, open up the **/etc/rsyslog.conf** file on log01 with nano to make some changes
 - I then commented out the following lines shown within the file...

![image](https://github.com/user-attachments/assets/32cb49a7-f62f-4622-acdb-a5530a23d27a)

***

 - After this I went and made a new file **/etc/rsyslog.d/sec350.conf**
 - Inside this file I added the following...

![image](https://github.com/user-attachments/assets/cd40dc27-2f05-44fb-ba5b-86b1eeb7a360)

***

 - Once all this was done I could cd into the **/etc/rsyslog.d/** directory to run the **wget** command

**sudo wget http://10.0.17.3/03-sec350.conf**

 - In here you can **cat** all the files within

***

 - To test, use the following commands in log01 and web01:

_**log01:**_

**systemctl restart rsyslog**
 
_**web01:**_

**logger -t SEC350 testing lol**

_**log01:**_

**sudo ls -lR --color /var/log/remote-syslog/**

**sudo cat /var/log/remote-syslog/web01-hadley/2025.02.02.SEC350.log** (the file name changes with the date its logged)

 - It should look like this:

![image](https://github.com/user-attachments/assets/7c7deb91-27fc-439a-a006-817459651c47)

***

# Logging Authorization Events

 - First go into web01 and edit the **/etc/rsyslog.d/sec350-client.conf** with the following information:

![image](https://github.com/user-attachments/assets/182103f7-30ef-4b15-ae63-63880fad005b)

***

 - Next I went into rw01 and started an ssh session into web01
 - BUT I absolutely butchered the password every time so it logged the failed attempts
 
***

 - Going back into mgmt01 and starting an ssh session into log01, I could then cd into the **/var/log/remote-syslog/web01-hadley/** directory and see the failed password attempts
 - Looks like the following:

![image](https://github.com/user-attachments/assets/561a6eb7-6dcb-4a6e-9dfa-20937de1f652)

***

# Logging Authorization Events

 - Before I started this I needed to make sure I could install tree.... which was proven to be an issue on these machines
 - Luckily commands were found to help combat this issue
 - I typed the following into log01:

**sudo sed -i s/mirror.centos.org/vault.centos.org/g /etc/yum.repos.d/CentOS-*.repo**

**sudo sed -i s/^#.*baseurl=http/baseurl=http/g /etc/yum.repos.d/CentOS-*.repo**

**sudo sed -i s/^mirrorlist=http/#mirrorlist=http/g /etc/yum.repos.d/CentOS-*.repo**

 - After this I could run **sudo yum update**
 - Then I could **sudo yum install tree** to make sure I have the tree package installed

***

 - in fw01, in vyos, I needed to type the following:

**set system syslog host 172.16.50.5 facility authpriv level info **

**commit**

**save**

 - Then in mgmt01 start an ssh to fw01 with an invalid user and password to log the attempts
 - back in log01, you should be able to see the failed attempts...

![image](https://github.com/user-attachments/assets/5460c5c8-047b-49d8-806d-b58cb6aa2fb3)

***

### END OF LAB