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

# 