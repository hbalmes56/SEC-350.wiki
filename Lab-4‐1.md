# Ensuring Connectivity

 - I first had to make sure that rw01 could ping web01 via static route
 - rw01 also needed to be able to browse to web01
 - wks01 could browse to web01
 - wks01 could browse to wazuh
 - and web01 could ping wazuh

***

# Creating Zone Policies on fw01

 - from here I went into fw01 and ran the following commands to update my firewall

**configure**

**set zone-policy zone WAN interface eth0**

**set zone-policy zone DMZ interface eth1**

**set zone-policy zone LAN interface eth2**

**commit**

**save**

***

# Default Drop and Log Rules Accross fw01

 - Then I ran some more commands in fw01 to set up drop and log rules...

**set firewall name WAN-to-DMZ default-action drop**

**set firewall name DMZ-to-WAN default-action drop**

**set firewall name WAN-to-DMZ enable-default-log**

**set firewall name DMZ-to-WAN enable-default-log**

**set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN**

**set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ**

**commit**

**save**

***

 - From here, I could then try pinging web01 from rw01, which failed from my new set rules
 - Then I could go into fw01 and run the **tail -f /var/log/messages | grep WAN** command to see my logs.

![{476C2DD2-A25F-4F31-A7EE-CE370D0D81CF}](https://github.com/user-attachments/assets/3f0309d0-0b01-4992-a4c7-0b5e414c924a)

***

# Allowing Inbound HTTP

 - I then had to create a rule to allow HTTP inbounds inside the WAN to DMZ network
 - I applied the following commands...

**set firewall name WAN-to-DMZ rule 10**

**set firewall name WAN-to-DMZ rule 10 action accept**

**set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"**

**set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3**

**set firewall name WAN-to-DMZ rule 10 destination port 80**

**set firewall name WAN-to-DMZ rule 10 protocol tcp**

**commit**

**save**

***

 - This will then run a failed wget command in rw01
 - To allow connections back out, I needed to run a few more commands...

**set firewall name DMZ-to-WAN rule 1 description "allow established connections back out"**

**set firewall name DMZ-to-WAN rule 1 action accept**

**set firewall name DMZ-to-WAN rule 1 state established enable**

**commit**

**save**

![{5CDCC648-FE9A-4EA8-8E4F-A40A3C302043}](https://github.com/user-attachments/assets/3151138a-8a9e-4f91-966b-cce5884fcfab)

***

# DMZ and LAN Traffic Firewalls

 - Then I needed to edit the connections between the DMZ and LAN network

**set firewall name LAN-to-DMZ default-action drop**

**set firewall name LAN-to-DMZ enable-default-log**

**set firewall name DMZ-to-LAN default-action drop**

**set firewall name DMZ-to-LAN enable-default-log**

**set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ**

**set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN**

**commit**

**save**

***

 - This allowed me to **cat /var/log/messages | grep 1514 | head -1** and **cat /var/log/messages | grep 1515 | head -1**

![{79035B31-EDF1-4960-ACBF-5FF3AB1F051F}](https://github.com/user-attachments/assets/df419d4a-84ee-4bd3-afa3-4515eb66a130)

![{2159DB4A-A58F-4A76-8778-0779F24CFA2B}](https://github.com/user-attachments/assets/21d61086-d740-4d3d-9e5d-b4c8ea7bde27)

***

# Allow Wazuh Agent Communications

 - I needed to make sure that my connections could go back out

**set firewall name DMZ-to-LAN rule 10 action accept**

**set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10**

**set firewall name DMZ-to-LAN rule 10 destination port 1514,1515**

**set firewall name DMZ-to-LAN rule 10 protocol tcp**

**set firewall name LAN-to-DMZ rule 1 action accept**

**set firewall name LAN-to-DMZ rule 1 state establish enable**

**commit**

**save**

![{ACE08A62-F0B4-4E23-BDDC-7281D47920D4}](https://github.com/user-attachments/assets/c8c264c1-f474-4c46-ae58-cbf736282906)

***

# LAN-to-WAN Firewall

**set firewall name LAN-to-WAN default-action drop**

**set firewall name LAN-to-WAN enable-default-log**

**set zone-policy zone WAN from LAN firewall name LAN-to-WAN**

**set firewall name LAN-to-WAN rule 1 action accept**

***

# WAN-to-LAN Firewall

**set firewall name WAN-to-LAN default-action drop**

**set firewall name WAN-to-LAN enable-default-log**

**set zone-policy zone LAN from WAN firewall name WAN-to-LAN**

**set firewall name WAN-to-LAN rule 1 description "allow connections back out"**

**set firewall name WAN-to-LAN rule 1 action accept**

**set firewall name WAN-to-LAN rule 1 state related enable**

**set firewall name WAN-to-LAN rule 1 state established enable**

***

 - LAN-to-WAN browsing session from wks01 to champlain.edu

![{7C7BBB94-5CA3-43FB-931E-ACF5331F1C62}](https://github.com/user-attachments/assets/ed89a00a-b7dd-4eaf-9e01-c2fd2edbe00d)

***
# LAN-to-DMZ Firewall

 - Needed to make some more rules ensuring 80/tcp from LAN to web01 and 22/tcp from mgmt01 to the DMZ

**set firewall name LAN-to-DMZ rule 10 description "allow 80/tcp from LAN to web01"**

**set firewall name LAN-to-DMZ rule 10 action accept**

**set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3**

**set firewall name LAN-to-DMZ rule 10 destination port 80**

**set firewall name LAN-to-DMZ rule 10 protocol tcp**

**set firewall name LAN-to-DMZ rule 20 description "allow 22/tcp from mgmt01 to DMZ"**

**set firewall name LAN-to-DMZ rule 20 action accept**

**set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10**

**set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29**

**set firewall name LAN-to-DMZ rule 20 destination port 22**

**set firewall name LAN-to-DMZ rule 20 protocol tcp**

***

 - web session from wks01 to web01

![{07935153-DB74-4B51-9057-B103744FCE6B}](https://github.com/user-attachments/assets/96ad09b9-9dd0-42af-8d30-cc470c1e2637)

***

 - ssh into web01 in mgmt01 with testwazuhafterfirewall username
 - show the security event in the wazuh tab

![{A92324B1-2571-4C2C-BB0F-B02AF71B7A04}](https://github.com/user-attachments/assets/c33b3ad5-9ad3-4dc2-bf7f-7507660e0e1a)

***

 - wget http://172.16.50.3

![{80ED9172-9CC2-4565-8F55-613D55AA8E1F}](https://github.com/user-attachments/assets/c6f7d21d-f058-435d-901a-78e0c9351104)

***

 - **show zone** on fw-mgmt

![{D3BF7EE2-66D2-4F39-B836-56F1E75F7A8D}](https://github.com/user-attachments/assets/3b8f536e-12e0-48a9-96e7-a0bf1b05ffe2)

***

 - **show firewall name LAN-TO-MGMT** on fw-mgmt

![{B9CEEE96-D121-4528-A4C8-867CF75C7CA4}](https://github.com/user-attachments/assets/a9fd22fd-f165-45f9-8cf6-9f60dbecedaa)

![{04A898A5-279E-43FC-854F-AD199E847E17}](https://github.com/user-attachments/assets/3c17b2cc-a758-42a6-9de8-e36c66ea6535)

***

 - **show firewall name MGMT-TO-LAN** on fw-mgmt

![{4D8C7F2F-9D7B-4E96-8306-308D3D0A2B5D}](https://github.com/user-attachments/assets/ffeff3aa-2a69-4f9e-bf11-3b3eb4798431)

***

 - From mgmt01, Run an ssh test on web01 with a tag that indicates that this is a test of fw-mgmt

![{1E5294EC-0E79-42AD-87B1-C7C03C401C20}](https://github.com/user-attachments/assets/74f46203-265b-4258-ab13-270bafc42c5b)

***

### END OF LAB