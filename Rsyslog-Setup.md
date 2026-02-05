# Rsyslog Server Side Setup (RHEL)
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

# Rsyslog Client Side Setup (RHEL/Debian)
Confirm that rsyslog is installed and running.

**Add server to send logs to** \
Create the file: `/etc/rsyslog.d/sec350.conf` and add the follwoing contents: `user.notice @<server ip address>` \
Restart the service

**Forwarding Authentication Events from Clients (Debian/RHEL)** \
Add the following line to `/etc/rsyslog.d/sec350.conf`: \
`authpriv.* @<server_ip_addr>`

**Test client-server connection** \
From the client send a message to the server with: `logger -t test <message>` \
From the server check for the message with `tail -f /var/log/messages` \
Output should look similar to this: \
<img width="940" height="184" alt="{C7D0A743-0A26-4A8D-A593-8E0273A38479}" src="https://github.com/user-attachments/assets/fd5484a5-ee92-440e-9d89-36ba689592bc" />

# Rsyslog Client Side Setup (Vyos)
Enter the following set of commands to enable Rsyslog on a Vyos firewall 
```
conf
set system syslog remote <server_ip_addr> facility authpriv level info
commit
save
```

# Increasing Time Resolution
By default rsyslog only records seconds. We want to increase this to microseconds and milliseconds at least for better diagnostic and auditing purposes. \
**Debain-based Systems**
Here the procedure is very straight-forward, simply comment out the following line under "Global Directives" in `/etc/rsyslog.conf` \
<img width="515" height="157" alt="{8E103139-C478-4BD5-A3E4-57B781672B30}" src="https://github.com/user-attachments/assets/908e1b88-d395-4fc7-a919-beaca491ca9c" /> \
Make sure to restart the rsyslog service for the changes to take effect.

**RHEL-based systems**
Similarly, simply comment out the following line in `/etc/rsyslog.conf/` \
<img width="513" height="124" alt="{BC4A496F-D5BA-449A-8844-D4449C0E115A}" src="https://github.com/user-attachments/assets/562d1c36-54c7-4b5c-a98b-c9f11283b053" /> \
Just as always, make sure to restart the rsyslog service for the changes to take effect.

# Applying Drop-in Files
Drop in files can do a lot of different things in rsyslog, in this case we used one to dynamically generate file names based on a devices hostname, date, and pid. Drop in files should go in the `/etc/rsyslog.d/` directory on the *server* side. Results of the logs can be found in `/var/log/remote-syslog/`.
