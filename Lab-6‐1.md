# Traveler Set up

 - Since I am just now doing this lab, and RW01 is no longer available, I did it on traveler instead.

***

 - I used firewall rules from earlier labs on my edge01 machine to configure
 - I ran into some issues with the nat forwarding rules so it took me FOREVER to get it to work... to be honest I am not really sure what I changed that fixed them but I got the screenshots so I am not complaining.
 - I was able to port forward on my traveler machine 

***

 - I went into my log01 to configure it as well with the correct IPs and information
 - from here I edited the netplan to allow for wazuh to run

***
 - Commands for passwordless user on linux:

**sudo useradd -m -d /home/hadley-jump -s /bin/bash hadley-jump**

**sudo mkdir /home/hadley-jump/.ssh**

**sudo chmod 700 /home/hadley-jump/.ssh**

**sudo chmod 600 /home/hadley-jump/.ssh/authorized_keys**

**sudo chown -R hadley-jump:hadley-jump /home/hadley-jump/.ssh**

***

 - Once wazuh was up and running I could get the deliverables for that

***

### END OF LAB