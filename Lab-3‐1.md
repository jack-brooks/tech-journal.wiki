Summary:
I used wireshark to see the ARP requests for the MAC address for my default gateway and tried to do the same with Google's DNS server but I was unable to get the MAC address.

Commands:
"arp -d" clears the ARP cache

Issues:
I could not run "arp -d" because I was not running command prompt as administrator.
Wireshark was not capturing anything because I was not capturing from Ethernet0.