We setup rocky linux on the dhcp computer.

The only issue I ran into was I changed my admin host name which screwed up everything and I couldn't log back in but this is why we have snapshots.

ssh is a command that allows you to log in to a user from a different computer so I was able to login to dhcp from wks which was useful. I just used commands I already know but it was cool being able to do that.

Setting a static IP: type "nmtui" > edit connetion > select ethernet > change IPv4 connection to manual and enter the correct info including DNS and domain name > set hostname