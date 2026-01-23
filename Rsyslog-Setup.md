# Rsyslog Server Side Setup
**Install Rsyslog** \
`sudo dnf install rsyslog`

**Enable TCP and UDP Reception** \
*Note:* This allows rsyslog to recieve data over tcp or udp. \
Edit `/etc/rsyslog.conf` and uncomment the two lines under "Provides UDP syslog reception" and "Provides UDP syslog reception". 

<img width="484" height="151" alt="{BEA73B26-C0C9-41CE-9957-27DCC02D3476}" src="https://github.com/user-attachments/assets/88e5ffa4-d92f-43b2-80ce-96aee582a356" />

Restart the service \
`sudo systemctl restart rsyslog` 


Verify the configuration was successful \
`netstat -tupan | grep 514`

# Rsyslog Client Side Setup
Confirm that rsyslog is installed and running.

**Add server to send logs to** \
Create the file: `/etc/rsyslog.d/sec350.conf` and add the follwoing contents: `user.notice @<server ip address>`

Restart the service

**Test client-server connection** \
From the client send a message to the server with: `logger -t test <message>` \
From the server check for the message with `tail -f /var/log/messages` \
Output should look similar to this: \
<img width="940" height="184" alt="{C7D0A743-0A26-4A8D-A593-8E0273A38479}" src="https://github.com/user-attachments/assets/fd5484a5-ee92-440e-9d89-36ba689592bc" />
