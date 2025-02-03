# Standardizing On Time

## rw01

 - I need to ensure the time zone is recorded within the syslog entries. Without it, it is hard to develop a cohesive timeline for events.
 - In rw01's main **rsyslog.conf** file, I commented out the following line to **NOT** use high precision timestamps.

![{58E1FAAB-DD62-4048-BC49-81BA64664C3E}](https://github.com/user-attachments/assets/2d8aed5c-65a7-44ea-8580-f18b99b77ddf)

***

 - I faced a slight issue when trying to grep, as it was just giving me the output: **binary file matches**
 - To fix this, I used the **grep -a** command.

***

# Apply Change to web01 and log01

 - Very similarly, I was able to comment out a similar line in the **rsyslog.conf** file in web01
 - Another similar line was found in the log01 config file. 
 - Make sure to **sudo systemctl restart rsyslog** after each change
 - Once more on log01 regular old **grep** was not working so I had to use **grep -a**

***

### END OF LAB