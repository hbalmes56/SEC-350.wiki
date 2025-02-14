# Wazuh Lab

***

# Installing Wazuh

 - The first part of this lab consisted of me ssh-ing into wazuh from mgmt01
 - I needed to run the following command: 

**curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i**

 - This command allowed me to install wazuh on my machine (although it took quite some time)
 - from here I could then navigate to **https://172.16.200.10** to see the wazuh server up and running!

![image](https://github.com/user-attachments/assets/489a4789-3812-4cf8-9157-91ecfc289fa6)

***

# Wazuh Agent on Web01

 - In the Wazuh terminal, I was able to navigate to the "Management" tab and then "Groups"
 - Here I added a new group called "linux"
 - After doing this I was able to go into the "Agents" tab to set the following information:

**Operating System: RPM amd64**
**Server Address: 172.16.200.10**
**Group: linux**

 - After all this was complete, wazuh provided me with a command that I was able to copy and paste into an ssh session into my web01 machine
 - After that command ran, I ran the following as well...

**sudo systemctl daemon-reload**
**sudo systemctl enable wazuh-agent**
**sudo systemctl start wazuh-agent**
**sudo systemctl status wazuh-agent**

![image](https://github.com/user-attachments/assets/2bf386aa-91d4-492f-8b1c-984f5faa9efe)

***

 - For the final deliverable I was tasked with remoting in via an invalid user
 - Firstly I went into the terminal and did ssh invaliduser@172.16.50.3
 - Then I was prompted to enter my password, which of course did not work
 - Then once I was denied access I could go back into my wazuh to see the invalid user showing.

![image](https://github.com/user-attachments/assets/8244fb5e-06b5-4ae8-8e42-03720478ea5b)

***

### END OF LAB