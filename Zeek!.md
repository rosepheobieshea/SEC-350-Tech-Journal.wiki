# Overview
Zeek is a network traffic monitoring application. Typically this application would be run on the firewall or other central network device, however promiscuous mode could not be enabled for the VM's interfaces so instead this will be a mock demonstration. 

# Installation and Configuration
## 1. Install:
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04//' | sudo tee /etc/apt/sources.list.d/security:zeek.list
```

```
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
```

```
sudo apt update && sudo apt upgrade
```

## 2. Configuration
For configuration throw away the original config file provided in `/opt/zeek/etc/` and create a new file called `node.cfg`. Copy the following into the file, making sure that the interface names actually match your own:
```
#SEC350
[logger]
type=logger
host=zeek-hermone
#
[manager]
type=manager
host=zeek-rose
#
[proxy-1]
type=proxy
host=zeek-rose
#
[worker-1]
type=worker
host=zeek-rose
interface=ens160
#
[worker-2]
type=worker
host=zeek-rose
interface=ens192
```

Then edit the network configuration in `/opt/zeek/etc/networks.cfg` to match the following:
```
#SEC350 NETWORKS
172.16.50.0/29  SEC350-DMZ
172.16.200.0/28 SEC350-MGMT
```

After this we need to change the format that zeek outputs. Add the following contents to `/opt/zeek/share/zeek/site/local.zeek`:
<img width="629" height="358" alt="image" src="https://github.com/user-attachments/assets/f3854c92-8717-4368-ac33-e89752e92331" /> \
Also, change the log rotation interval: \
<img width="624" height="274" alt="image" src="https://github.com/user-attachments/assets/bae3ba59-a688-4bca-8db8-dfdcfe8a88a1" /> \

## 3. Root Privileges 
Zeek needs elevated privileges from most all of its actions. Preform the follwing commands to make this happen:
```shell
$ sudo su
# echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
# source /root/.profile
```
Then echo your $PATH to make sure it worked. Output should contain an entry like `:/opt/zeek/bin`

# Usage
## Console
+ `zeekctl` - Loads the zeek CLI console
+ `deploy` - Deploys the new installation
+ `status` - Shows status and active nodes

## Processing PCAPs
Zeek can be used to parse PCAP files if you don't have it configured for live-monitoring. From any directory run: \
`/opt/zeek/bin/zeek -C -r <path-to-.pcap> policy/tuning/json-logs.zeek`

You can generate PCAPs from your firewall with a command like this: \
`timeout 60 tcpdump -i <interface> -w /tmp/<anme>.pcap port <port_number>`