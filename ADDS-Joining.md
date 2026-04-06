Cuz i forogot how to do this 

fw rules
<img width="506" height="354" alt="image" src="https://github.com/user-attachments/assets/fbf2d590-bd76-46e8-900b-ec30ad978d94" /> \
```
tcp ports:
135
464
389
636
3268
3269
53
94152-65635
88
445
9389

udp ports:
123
464
389
53
88
```
On win server:
open win server manager > add roles and features > server rolse and features > check adds and dns server stuff
go through installation, promote server to dc controller when prompted. then set up dns reverse lookup zone for net segment and add ptr records for wks01 and server in fwd lookup zones
dont forget to create named domain admin user
dont forgert to group policy object to allow admin permissions to new user ***DO MORE RESEARCH ON THIS FOR FINAL DOCU***

on client:
go to network settings and set dns server to ad controller ip address
go to ocmputer properties and join the computer to the domain

I just moved mgmt02 over to lan temp to install wazuh and manually typed in the command cuz im a chud and couldn't install ssh on windows server :'( '

# Group Policy Stuff
on server:
go to gpo management
create new gpo
right click and edit
go to computer config > prefs > control panel settings > local users and groups > right click new local group 
action update
group nameL administrators (built-in) *can select from drop down*
memebers: ROSE-DOMAIN\rose-adm
<img width="397" height="455" alt="image" src="https://github.com/user-attachments/assets/95381567-13f3-4b83-b513-a0a20be596b1" />

on client:
gpupdate /force