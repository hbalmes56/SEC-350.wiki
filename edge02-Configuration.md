**set firewall name DMZ-to-LAN default-action 'drop'**

**set firewall name DMZ-to-LAN enable-default-log**

**set firewall name DMZ-to-LAN rule 1 action 'accept'**

**set firewall name DMZ-to-LAN rule 1 state established 'enable'**

**set firewall name DMZ-to-LAN rule 1 state related 'enable'**

**set firewall name DMZ-to-LAN rule 10 action 'accept'**

**set firewall name DMZ-to-LAN rule 10 description 'allow wazuh on dmz to lan'**

**set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'**

**set firewall name DMZ-to-LAN rule 10 destination port '1514,1515'**

**set firewall name DMZ-to-LAN rule 10 protocol 'tcp'**

**set firewall name DMZ-to-WAN default-action 'drop'**

**set firewall name DMZ-to-WAN enable-default-log**

**set firewall name DMZ-to-WAN rule 1 action 'accept'**

**set firewall name DMZ-to-WAN rule 1 state established 'enable'**

**set firewall name DMZ-to-WAN rule 1 state related 'enable'**

**set firewall name DMZ-to-WAN rule 999 action 'accept'**

**set firewall name DMZ-to-WAN rule 999 description 'ping from nginx to wan'**

**set firewall name DMZ-to-WAN rule 999 protocol 'icmp'**

**set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'**

**set firewall name LAN-to-DMZ default-action 'drop'**

**set firewall name LAN-to-DMZ enable-default-log**

**set firewall name LAN-to-DMZ rule 1 action 'accept'**

**set firewall name LAN-to-DMZ rule 1 state established 'enable'**

**set firewall name LAN-to-DMZ rule 1 state related 'enable'**

**set firewall name LAN-to-DMZ rule 22 action 'accept'**

**set firewall name LAN-to-DMZ rule 22 description 'ssh from mgmt01 on lan to dmz'**

**set firewall name LAN-to-DMZ rule 22 destination port '22'**

**set firewall name LAN-to-DMZ rule 22 protocol 'tcp'**

**set firewall name LAN-to-DMZ rule 22 source address '172.16.150.10'**

**set firewall name LAN-to-DMZ rule 80 action 'accept'**

**set firewall name LAN-to-DMZ rule 80 description 'http from lan to nginx on dmz'**

**set firewall name LAN-to-DMZ rule 80 destination address '172.16.50.3'**

**set firewall name LAN-to-DMZ rule 80 destination port '80'**

**set firewall name LAN-to-DMZ rule 80 protocol 'tcp'**

**set firewall name LAN-to-WAN default-action 'drop'**

**set firewall name LAN-to-WAN enable-default-log**

**set firewall name LAN-to-WAN rule 1 action 'accept'**

**set firewall name WAN-to-DMZ default-action 'drop'**

**set firewall name WAN-to-DMZ enable-default-log**

**set firewall name WAN-to-DMZ rule 1 action 'accept'**

**set firewall name WAN-to-DMZ rule 1 state established 'enable'**

**set firewall name WAN-to-DMZ rule 1 state related 'enable'**

**set firewall name WAN-to-DMZ rule 22 action 'accept'**

**set firewall name WAN-to-DMZ rule 22 description 'ssh from wan to jump on dmz'**

**set firewall name WAN-to-DMZ rule 22 destination port '22'**

**set firewall name WAN-to-DMZ rule 22 protocol 'tcp'**

**set firewall name WAN-to-DMZ rule 80 action 'accept'**

**set firewall name WAN-to-DMZ rule 80 description 'http from wan to nginx on dmz'**

**set firewall name WAN-to-DMZ rule 80 destination address '172.16.50.3'**

**set firewall name WAN-to-DMZ rule 80 destination port '80'**

**set firewall name WAN-to-DMZ rule 80 protocol 'tcp'**

**set firewall name WAN-to-LAN default-action 'drop'**

**set firewall name WAN-to-LAN enable-default-log**

**set firewall name WAN-to-LAN rule 1 action 'accept'**

**set firewall name WAN-to-LAN rule 1 state established 'enable'**

**set firewall name WAN-to-LAN rule 1 state related 'enable'**