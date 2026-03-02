# Vyos Commands
*Note:* Vyos is a lot like Cisco IOS, where you have to enter a config mode to change settings. Make sure you commit and save any changes you make before exiting config mode, lest they be lost. 

## Monitoring traffic
```
monitor traffic interface <interface>
```

## Setting the hostname
```
configure
set system host-name <hostname>
commit
save
```

## Deleting DHCP Addresses from Interfaces
```
delete interfaces ethernet <interface> address dhcp
commit
save
```

## Setting a Description for an Interface
```
set interfaces ethernet <interface> description <description>
```

## Setting an IP Address for an Interface
```
set interfaces ethernet <interface> address <ip address/subnetmask>
```

## Set default gateway
```
set protocols static route 0.0.0.0/0 next-hop <default gateway>
```

## Set DNS Server
```
set system name-server <dns server ip addr>
```

## Configuring NAT Forwarding (Example Values Kept)
```
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```

## Configuring DNS Forwarding (Example Values Kept)
```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
```

## Changing the Password
```
set system login user <name> authentication plaintext-password <password>
```

# Conecpts
## Interfaces
Interfaces are the hardware connections where the firewall connects to the network. Depending on your hardware and install configuration they may be called different things such as eth1 or ens192 and so on. You can set more human freindly names for these interfaces with the command:
```
set interfaces ethernet <interface> description <description>
```
For my system that might look something like:
```
set interfaces ethernet eht0 description WAN
```
It is important to remember that these names are only there as descriptions and are not associated with zones or firewall rules.

## Zones
Zones are essentially names for interfaces that the operating system to use. This is useful if you have multiple interfaces that you want to fall under the same security policy, for example if you have multiple interfaces functioning as LAN networks. It also makes managing different firewall assignments easier as you can say "assign this firewall to the LAN zone" rather than "assign this firewall to eth1". 

Let's pretend I'm setting up a simple WAN and LAN network. You can assign a zone to an interface like this:
```
set firewall zone LAN interface eth1
```
```
set firewall zone WAN interface eth0
```
Now let's jump the gun a bit and pretend I've already set up some firewall rules under the firewall "LAN-to-WAN". I want to assign that firewall to my new zone:
```
set firewall zone <Destination Zone> from <Source Zone> firewall name <ipv4-rule-set-name>
```
```
set firewall zone WAN from LAN firewall name LAN-to-WAN
```
This is a little tricky because it seems like the syntax is backwards at first. If you get confused think about how the traffic would flow with your firewall rules and then apply that to your zone assignments. For my firewall "LAN-to-WAN" my traffic is originating from the LAN (source) and then going to the WAN (destination). I know my WAN zone is the destination so I need to flip that and put the zone first in the command. 

## Firewalls
A firewall is a set of rules that decide what network traffic is allowed through them. There are five basic steps when creating a new firewall from scratch:
1. Set a name
2. Set a description
3. Define a default action (e.g. accept everything or drop everything)
4. Add rules. Possible actions include:
  * Description
  * Action
  * Source or destination address
  * Source or destination port
  * Protocol
5. Commit and save \
*Note:* Firewall names and descriptions are very different things. The firewall name is what you and the system use to call up the firewall and the set of rules you have set within it. The name can technically be anything you want but it's a *really* good idea to set it to something that indicates which interfaces it is for, and the direction of traffic. The description is only there for you and is not used by the system. This is a good place to be a lot more verbose about what the firewall does. For example I would name my firewall "WAN-to-LAN" and give it the description: "firewall rule set for traffic coming from the WAN and going into the LAN". \
Lets take a look at an example. In this situation I'm going to set up rules for traffic from my WAN to DMZ. I want it to be pretty locked down and only allow necessary services. 
```
set firewall ipv4 name WAN-to-DMZ description "firewall from WAN net to DMZ net"
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name WAN-to-DMZ default-log
```
So far I've set up a description and told the firewall to by default drop all traffic coming into it and log the events. Now I want to allow traffic for my web server through on port 80 and 443. I also want to allow SSH to a jump box I've set up
```
set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow return traffic from previously established connections"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow web traffic to web server"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 10.0.2.15
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 443
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH traffic to jump box"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 10.0.2.14
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
```
It's important to keep in mind there are two sides to this coin. I've allowed traffic from the WAN into the DMZ, but that traffic is going to have to come back out through the DMZ-to-WAN firewall. 