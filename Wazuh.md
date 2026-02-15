# Server Installation
Installing Wazuh can be a bit tricky as the installation is very sensitive/picky. Here are some tips for a successful first try:
* Update packages before attempting install
* Reboot the machine
* Ensure no other services are trying to use port 443
Then you can run:
``` 
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh
sudo chmod +x wazuh-install.sh
sudo ./wazuh-install.sh -i -a
```
When the install finishes, it will give you a randomly generated default password for the admin account. *Write this down and do not loose it!!*
If you have a local firewall enabled (which I hope you do), you will also need to allow ports `1514` and `1515`. This allows the client/agent to communicate with the server and authenticator. You will also need to allow port `443` so you can communicate with the web console from other devices. If all goes well you should be able to access a page which looks like this: \
<img width="1279" height="762" alt="image" src="https://github.com/user-attachments/assets/a6281385-c885-4762-a865-1ac5018ddf37" />


# Client Installation
Thankfully Wazuh holds you hand a bit through setting up clients. To start the proccess go to the web console and open Wazuh>Agents>Deploy new agent. You'll be greeted by a window that looks like this: \
<img width="1165" height="630" alt="image" src="https://github.com/user-attachments/assets/cac4e1f2-95e6-43df-908d-8707721b1581" /> \
Fill in the appropriate system details for your agent. For the server address, make sure to put in the IP address of your Wazuh *server*, not the address of the agent you're trying to set up. Copy the commands it provides you into the agent device. \
Like the server, you will have to allow ports `1514` and `1515` through the firewall to enable communication with the server. If all goes well your new agent should show up in the graphical console automatically. \
<img width="1271" height="503" alt="image" src="https://github.com/user-attachments/assets/1d93816d-c458-46f0-909e-d0864963503e" />


# Troubleshooting
If you're having difficulties the logs for server or agent are kept in the directory `/var/ossec/logs/ossec.log` 