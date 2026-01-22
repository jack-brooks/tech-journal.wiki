Setting up Apache in rocky and I'm already regretting taking this major.

I've been using an old default login for champuser so I had to find the new one which is just 25 instead of 22 in the password. Then I set up my network device which wasn't mentioned in the lab so it took me a while to figure out that was an issue. 

Now that I actually can do the lab I tried to install Apache on the 'YourFirstName' but it said it had to be on the root account so I did that but I don't know if I just set up my accounts wrong, either way it downloaded.

I didn't run into any issues, following the commands was easy enough. I thought the update was done so I was confused why my commands weren't working but it was just "frozen" for a couple minutes then I was able to input again.

Commands used:
Create a new user with its own password -> sudo useradd -m YourFirstName && sudo passwd YourFirstName

Add your new user to the wheel(admin) group -> sudo usermod -aG wheel YourFirstName

Change your root account's default password ->  sudo passwd root

Change your system's hostname permanently: sudo hostnamectl set-hostname "HostName"

"ping -c1 google.com" -> pings once

install Apache/httpd -> dnf install -y httpd

start on boot -> sudo systemctl enable httpd

start apache service -> sudo systemctl start httpd

check status -> sudo systemctl status httpd | grep -i “active”

Allow HTTP through the firewall -> sudo firewall-cmd --permanent --add-port=80/tcp

Reload firewall config -> sudo firewall-cmd --reload

Verify that firewall is open -> sudo firewall-cmd --query-port=80/tcp

curl web server -> curl -s http://Your_IP_Here | grep -i "powered by rocky linux"   

