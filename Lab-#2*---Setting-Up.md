Setting up something similar to what I did in [Lab-02 DNS+ADDS](https://github.com/jack-brooks/tech-journal/wiki/Lab-02---DNS---ADDS) but I didn't really document anything there SO I'll do it here.


# Instructions:
***
1. Change Computer Name: Local Server > Computer Name > Change... > Change it to something simple, for this lab I chose SP26-BROOKS-SRV > Restart Computer to confirm<br><br>
2. Add ADDS: Manage > Add Roles And Features > Active Directory Domain Service > continue to Install > Notifications (the flag) > Promote to domain controller > Add a new forest (I name mine jack.local) > confirm NetBIOS name > continue to Install<br><br>
3. Creating a Domain Admin Account: Tools > Active Directory Users and Computers > jack.local > Users > Add > User > I made my logon name "jack.adm" > Password Never Expires > when created... > properties > Member Of > Domain Admins