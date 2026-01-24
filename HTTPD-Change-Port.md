Downloaded Vim: sudo dnf install vim

Go to file needing change: sudo vim /etc/httpd/conf/httpd.conf

i to insert

add "Listen 8008" below the text that says "Listen 80"

after the change restart apache: sudo systemctl restart httpd

allow port 8008 through firewall: sudo firewall-cmd --permanent --add-port=8008/tcp

reload firewall: sudo firewall-cmd --reload