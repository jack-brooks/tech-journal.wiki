Setting up something similar to what I did in [Lab-02 DNS+ADDS](https://github.com/jack-brooks/tech-journal/wiki/Lab-02---DNS---ADDS) but I didn't really document anything there SO I'll do it here.


# Instructions:
***
1. Change Computer Name: Local Server > Computer Name > Change... > Change it to something simple, for this lab I chose SP26-BROOKS-SRV > Restart Computer to confirm<br><br>
2. Add ADDS: Manage > Add Roles And Features > Active Directory Domain Service > continue to Install > Notifications (the flag) > Promote to domain controller > Add a new forest (I name mine jack.local) > confirm NetBIOS name > continue to Install<br><br>
3. Creating a Domain Admin Account: Tools > Active Directory Users and Computers > jack.local > Users > Add > User > I made my logon name "jack.adm" > Password Never Expires > when created... > properties > Member Of > Domain Admins<br><br>

### Joining the Domain
***
I'm making a whole section for this because I spent 2 hours trying to fix an issue.<br>
1. FIRST OFF! Change the IPs, I picked 10.0.5.1 for my server and 10.0.5.2 for my workstation.<br>
2. Double check there is an A record, if not, create one and use your servers IP
3. Make the workstation DNS your server's IP
4. You can test connectivity by pinging the Ip or by computer name
5. When joining the domain use the Domain Admin credentials we created earlier

Some commands I used to "diagnose" the problem:<br>
- dcdiag /test:services
- dcdiag /fix
- ipconfig /flushdns
- ipconfig /registerdns

### Joining the Domain: Rocky Linux
***
I'm having a different issues where nothing can connect to the internet because AD DS and DNS are offline and waiting for each other to start.<br>
My troubleshooting steps:<br>
1. In powershell: Get-Service adws, kdc, netlogon, dns | Select Name, Status<br>
- all were running so those were not the problem<br>

**IT WAS ACTUALLY A BACKEND PROBLEM AND I SPENT DAYS TRYING TO FIX SOMETHING I COULD NOT FIX!!**