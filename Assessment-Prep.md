Assessment Prep:

Password for EVERYTHING: FuckingPassword8!

Open default passwords

Part 1 -> Environment set up
- 
FW01:
* Set up Network Devices, LAN for everything except fw01 which is both. Make net0 WAN. Take note of MAC addresses.
* Select 1 in FW01 to configure network using the MAC addresses.
* Select 2 to set up IP addresses. Assigned WAN IP: 10.0.17.106/24
* Upstream Gateway is 10.0.17.2, as well as name server
* Respond no to DHCP, enter to bypass IPv6, say no to HTTP
* Select 2 again to set up LAN, IP: 10.0.5.2/24
* no upstream, press enter
WKS01:
* File Explorer > Right Click This PC > Properties > Change Settings > Change > wks01-jack
* Creating a Local Admin: lusrmgr.msc > new local user > jack.brooks-loc > Administrators Group
* Go to 10.0.5.2 in google to configure fw01 gui
* System Wizard: HOSTNAME-> fw1-jack, DOMAIN -> jack.local, DNS -> 8.8.8.8, RFC1918 -> uncheck "block private networks..."
* Test both fw01 and wks01 connection

Part 2 -> DNS + ADDS Role
- 
* Start ad01, product key -> do later
* In Server Manager...
* IP: 10.0.5.5
* Mask: 255.255.255.0
* Gateway: 10.0.5.2
* DNS: 10.0.5.2
* If pop-up, select yes
* Computer name: ad01-jack
* Manage > Add roles... > ADDS > Add Features > restart destination server
* Promote that server to domain controller
* create new forest and name it jack.local
* Enter DSRM password
* Wait for Reboot...
DNS RECORDS:
* DNS > DNS Manager > Forward Lookup Zone > jack.local > New Host
* fw01-jack, check create associated PTR
* Reverse Lookup Zone > New Zone... > 10.0.5.X
* Create new zones by going back to uncheck and recheck update associated PTR
CREATE USERS:
* AD DS > Active Directory Users... > Users > New > User > jack.brooks-adm > add to group > Domain Admins
* Redo last step but without the group and -adm
WKS01:
* Set wks01 DNS to 10.0.5.5
*in powershell, nslookup 10.0.5.2, test pings
* Control Panel > System and Security > System > Change domain to jack
* go back to ad01 Active Computers and check for wks01
* login on wks01 as jack.brooks@jack

Part 3 -> Linux
- 
* in dhcp...
* nmtui > edit connection > select ethernet > change IPv4 connection to manual and enter the correct info, including DNS and domain name > set hostname
* IP: 10.0.5.3/24
* Gateway: 10.0.5.2
* DNS: 10.0.5.5
* Search Domain: jack.local
* Hostname: dhcp01-jack
* sudo useradd -m jack && sudo passwd jack > sudo usermod -aG wheel jack
* go ad01 and add A and PTR for dhcp01 in DNS Manager
* download PuTTY for ssh adn login as dhcp01-jack
* cd /home > mkdir sys255 > sudo yum install -y tree 

Part 4 -> DHCP
- 
* in ad01...
* Server Manager > IE Enhanced... > Admins: OFF 
* on PuTTY open dhcp01-jack
* sudo dnf install -y dhcp-server
* sudo -i
* cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf/dhcpd.conf.bak
* vi /etc/dhcp/dhcpd.conf
* enter:
<img width="922" height="551" alt="image" src="https://github.com/user-attachments/assets/9ce4635e-7b9f-4e97-9628-1c3b2571de0c" />

* :wq to save and exit
* systemctl start dhcpd
* systemctl status dhcpd
* systemctl enable dhcpd
* firewall-cmd --add-service=dhcpd --permanent
* firewall-cmd reload
* firewall-cmd --list-all
* on wks01...
* go to IPv4 properties and change it to use dynamic rather than static
* POWERSHELL: ipconfig /release > ipconfig /renew > ipconfig /all

Part 5 -> AD DS and Group Policy
- 
* on ad01...
* Server Manager > Tools > Active Directory Users... > jack.local > New > Organizational Unit > SYS255 > add Accounts, Computers, and Groups
* Accounts > create users alice, bob, and charlie
* Drag WKS01 from Computers into SYS255 Computers
* Groups > add custom-desktop (Global, Security) > add alice and bob
* Tools > Group Policy Management > SYS255 > Create GPO... > sys255-desktop > edit > remove authenticated users from filter > add custom-desktop > add Domain Computers 
* Delegation > Advanced > uncheck Apply Group Policy > deny
* sys255-desktop > edit > user config > administrative temp > desktop > remove recycle bin > enable
* Group Policy Management > SYS255 > Computers > new GPO DisableLastLogin > apply to Domain Computers, remove Authenticated Users
* Policies > Windows Settings > Security Settings > Local Policies > Security Options don't display last signed-in > enabled