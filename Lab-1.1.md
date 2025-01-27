# Configuring rw01

 - The first deliverable was to configure our rw01 machine
 - I first had to make sure that the machine was connected to my WAN on its network adapter
 - Then I could boot up the machine and get working

***

 - I needed to make a sudo user for myself and set a password
 - I ran the following commands to do so...

**adduser hadley**

**passwd hadley**

**usermod -aG sudo hadley**

**hostnamectl set-hostname rw01-hadley**

 - From here I was able to add a static ip for the machine (**10.0.17.11**) with a subnet (**255.255.255.0**) and a default gateway (**10.0.17.2**)

 - I could then navigate to the champlain website on my rw01 machine.

![image](https://github.com/user-attachments/assets/46e2cb29-cfd4-41b4-bc64-d1ec2bfd6d2d)

***

# Configuring fw01

 - I first had to make sure that my fw01 machine was running on the WAN (network adapter 1) the DMZ (network adapter 2) and the LAN (new network)
 - Then I booted up the machine to configure it

***

 - In fw01 we need to enter the configure terminal to set the hostname with the commands:

**configure**

**set system host-name fw01-hadley**

**commit**

**save**

 - then you can exit out of this terminal by typing **exit**

***

 - After all those commands are complete, I went back into the configuration terminal to set the interfaces with the following commands:

**set interfaces ethernet eth0 description SEC350-WAN**

**set interfaces ethernet eth1 description HADLEY-DM2 (I accidentally did DM2 instead of DMZ but nobody needs to know...)**

**set interfaces ethernet eth1 description HADLEY-LAN**

**commit**

**save**

 - Then you can **exit** once more

It should look like this...

![image](https://github.com/user-attachments/assets/59b929d7-8b73-49da-adb0-e0c2e02e932f)

***

 - From here you can add the IP addresses  (in configuration mode) to the interfaces with these commands:

**set interfaces ethernet eth0 address 10.0.17.111/24**

**set interfaces ethernet eth1 address 172.16.50.2/29**

**set interfaces ethernet eth2 address 172.16.150.2/24**

**commit **

**save**

***

 - Finally I was able to test everything by pinging google.com successfully

![image](https://github.com/user-attachments/assets/63bff7f3-0be8-4c69-aad3-9f1a98e0ca76)

***

# Configuring web01

 - First I made sure that web01 was on my DMZ network adapter
 - Then I booted up the machine to configure it

***

 - On web01 I was able to go into the nmtui configuration to set an IP address (**172.16.50.3/29**), default gateway (**172.16.50.2**) and hostname (**web01-hadley**) for my machine
 - Then I could set a new sudo user to my machine and set a password as well by running the following commands:

**sudo adduser hadley**

**passwd hadley**

**usermod -aG wheel hadley**

***

# Configuring fw01 for NAT and DNS Forwarding on fw01

 - I had to do a little more configuration in fw01 to allow for NAT and DNS Forwarding
 - So I booted back into fw01

***

 - I had to run the following commands to do so:

**configure**

**set nat source rule 10 description "NAT from DMZ to WAN"**

**set nat source rule 10 outbound-interface eth0**

**set nat source rule 10 source address 172.16.50.0/29**

**set nat source rule 10 translation address masquerade**

**commit**

**save**

***

 - After all these lengthy commands I could then ping 8.8.8.8

![image](https://github.com/user-attachments/assets/30519c30-efa8-4f6c-9419-1008f4ae2fe0)

 - I still could not ping gogle.com on web01, so I needed to do a couple more things

***

 - To configure DNS forwarding on the DMZ network, I ran the following commands:

**configure**

**set service dns forwarding listen-address 172.16.50.2**

**set service dns forwarding allow-from 172.16.50.0/29**

**set service dns forwarding system**

**commit**

**save**

 - This then allowed me to ping google.com

![image](https://github.com/user-attachments/assets/81eccf75-6fa7-494b-a946-b186b3fcdcde)

***

# Configuring log01

 - First I made sure that my log01 was on the DMZ network 
 - Then I booted up the machine to configure it

***

 - Once again I used nmtui to set the hostname (**log01-hadley**), the IP address (**172.16.50.5/29**), and the default gateway (**172.16.50.2**)
 - I followed the same commands as web01 had to add a sudo user and password for myself
 - I was then able to show a successful ifconfig and successfully ping google.com as well

![image](https://github.com/user-attachments/assets/d298ab6d-4e8a-40f1-8206-d4118053c378)

***

# Configuring httpd on web01

 - I had to go back into web01 to install the httpd service with the following commands:

**sudo yum install httpd**

**sudo systemctl start httpd**

**sudo systemctl status httpd**

***

 - Then I needed to make sure that my firewall was properly configured by running the following commands:

**firewall-cmd --permanent --zone=public --add-service=http**

**firewall-cmd --permanent --zone=public --add-service=https**

**firewall-cmd --permanent --zone=public --add-port=80/tcp**

**firewall-cmd --permanent --zone=public --add-port=443/tcp **

**firewall-cmd --reload**

***

 - from here I could go back into my rw01 machine to connect the web server
 - I had to go into the settings for the Wired Connection to do so, and add a new route with the address (**172.16.50.0**), netmask (**255.255.255.248**), and gateway (**10.0.14.111**)
 - Then I made sure to save my changes

***

 - From here I could run the command (in rw01) sudo systemctl restart NetworkManager
 - I struggled a little bit here but restarted all my machines and reran some previous commands to get everything working again
 - Unfortunately my FireFox was being weird and froze up on me, so I had to improvise here
 - I used the curl command to show my access to the http web page, and also successfully pinged 172.16.50.3

![image](https://github.com/user-attachments/assets/42b00dbf-53b3-44e8-a061-13326f536a0a)

![image](https://github.com/user-attachments/assets/7c01a35c-9214-4264-ac9f-2e8fbb432db3)

***

# Configuring rsyslog Services on log01

 - Time to go back to log01!

***

 - I had to open up port 514 for TCP and UDP on my machine, so I ran the following commands:

**firewall-cmd --permanent --zone=public --add-port=514/tcp**

**firewall-cmd --permanent --zone=public --add-port=514/udp**

**firewall-cmd --reload**

***

 - Then I had to ensure that my **rsyslog.conf** file was updated to allow my port to receive logs
 - I went into the **/etc/rsyslog.conf** file with the vi editor and uncommented the following lines...

![image](https://github.com/user-attachments/assets/dd34b1b0-075a-4048-b881-a9c6a9302308)

 - Then I did :wq to save the file and restarted the rsyslog 

***

# Configuring rsyslog Client on web01

 - I had to install rsyslog on my web01 by running the command:

**sudo yum install rsyslog**

 - From here I could open up the **/etc/rsyslog/sec350.conf** file with the vi editor
 - I had to add the line:

![image](https://github.com/user-attachments/assets/c4140e68-9092-4a94-b591-1b0bae407375)

 - Then I could restart rsyslog once more 

***

 - Back on log01 I then ran the command sudo tail -f /var/log/messages to view the most recent log messages
 - On web01 I could then run the following commands:

**sudo systemctl restart rsyslog**

**logger -t test TestFromWeb01ToLog01**

 - After running these commands I was able to see the following on my log01 machine:

![image](https://github.com/user-attachments/assets/20702a42-da61-40cf-acd5-4bdc3948925f)

***

# rw01->SSH->web01->SSH->log01

 - This part of the lab was very easy!
 - I went back onto rw01 and used an SSH session to log into web01
 - From there I used another SSH session to log into log01

![image](https://github.com/user-attachments/assets/673cf465-1fa2-4a6c-9b82-ea8e2582c13e)

***

### END OF THE LAB