# Firewall Ports
ADDS uses a bunch of different ports. Create port groups to more easily manage them like this: \
<img width="506" height="354" alt="image" src="https://github.com/user-attachments/assets/fbf2d590-bd76-46e8-900b-ec30ad978d94" /> 
|tcp ports:|udp ports:|
-----------|-----------
|135|
||123|
|464|464|
|389|389|
|636|
|3268|
|3269|
|53|53|
|94152-65635|
|88|88|
|445|
|9389|

# Installing and Enabling ADDS
On Windows server:
+ Open win server manager > add roles and features > server rols and features > check adds and dns server boxes
+ Go through installation, promote server to Domain Controller when prompted.
+ Set up dns reverse lookup zone for network segment. Add PTR records for wks01 and server in forward lookup zones.
+ Create named domain admin user
  + *Note:* You may have to create a Group Policy Object which will actually give the account administrative privileges. Please see the next section if this is the case.

# Joining Clients to Domain
+ Go to network settings and set DNS server to the AD controller's ip address.
+ Go to computer properties and join the computer to the domain
<img width="422" height="479" alt="image" src="https://github.com/user-attachments/assets/00b35d6f-f970-4944-9ab7-f5c96ad0348e" />

# Group Policy Stuff
On AD Server:
+ Go to the Group Policy management application > Group Policy Objects.
+ Create new GPO, name it at your whimsy. Right click and edit.
+ Go to Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups > right click New Local Group 
+ Set the following values:
  + Action: Update
  + Group Name: Administrators (built-in) *Note: This can be selected from the drop-down menu*
  + Members: ROSE-DOMAIN\rose-adm
<img width="397" height="455" alt="image" src="https://github.com/user-attachments/assets/95381567-13f3-4b83-b513-a0a20be596b1" />

On client:
Run:
`gpupdate /force`