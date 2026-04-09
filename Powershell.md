## Powershell Scripting

Get-ADComputer shows all computers on the AD<br>
You can PSSession (which is like ssh) by using Enter-PSSession -Computername COMP01-JACK<br>
***
## Parameter Work
### Script For resolving IPs from text file<br>
in this case "servers.txt" just had a list of website names<br>
param(<br>
[string] $type, [string] $servers<br>
)<br>
foreach ($server in (Get-Content $servers))<br>
{<br>
Resolve-DnsName $server -type 4type | Select-Object Name, IPAddress<br>
}<br>
# Output:
executed line: .\resolve.ps1 -type "A" -servers .\servers.txt<br>
<img width="209" height="186" alt="image" src="https://github.com/user-attachments/assets/5bdd3de2-812e-4906-9915-5cd2014ff024" />
