# Vyos Commands
*Note:* Vyos is a lot like Cisco IOS, where you have to enter a config mode to change settings. Make sure you commit and save any changes you make before exiting config mode, lest they be lost. 

**Setting the hostname**
```
configure
set system host-name <hostname>
commit
save
```

**Deleting DHCP Addresses from Interfaces**
```
delete interfaces ethernet <interface> address dhcp
commit
save
```

**Setting a Description for an Interface**
```
set interfaces ethernet <interface> description <description>
```

**Setting an IP Address**
```
set interfaces ethernet <interface> address <ip address/subnetmask>
```

**Set default gateway**
```
set protocols static route 0.0.0.0/0 next-hop <default gateway>
```

**Set DNS Server**
```
set system name-server <dns server ip addr>
```
