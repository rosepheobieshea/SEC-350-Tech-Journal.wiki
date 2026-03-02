## Installation (Ubuntu)
[Official Guide](https://documentation.ubuntu.com/server/how-to/networking/install-isc-kea/)
Install kea with:
```
sudo apt update
sudo apt install kea-dhcp4-server
```

## Configuration
Go to `/etc/kea/` and throw the default config file away. Copy the contents of [this file](https://github.com/rosepheobieshea/SEC-350-Tech-Journal/blob/main/kea-dhcp4.conf) to a file called kea-dhcp4.conf. \
Start kea and check it's status:
```
sudo systemctl enable kea-dhcp4-status
sudo systemctl start kea-dhcp4-status
sudo systemctl status kea-dhcp4-status
```

Double check to make sure your host's firewall will allow traffic through or is disabled. 