Commands used to set up a DHCP on a Windows CLI machine using powershell:<br>
1. Install-WindowsFeature DHCP -IncludeManagementTools<br>
- Installs the DHCP server role and the necessary tools.

2. Add-DhcpServerInDC -DnsName jack.local -IPAddress 10.0.5.6<br>
- Creates the DHCP server using the DNS name and IP

3. Add-DhcpServerv4Scope -Name "jack.local" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0 -State Active
- Creates and activates scope

4. Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -OptionId 3 -Value 10.0.5.2
- Sets Default Gateway

5. Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -OptionId 6 -Value 10.0.5.6
- Sets DNS 

**10.0.5.0 should be netID, 10.0.5.2 should be default gateway, and 10.0.5.6 should be DNS**


***

### Verification Steps:
**Always double check!**
- Get-Service dhcpserver >> is/is not running
- Get-DhcpServerInDC >> check for server IP (10.0.5.6)
- Get-DhcpServerv4Scope >> shows DHCP scope
