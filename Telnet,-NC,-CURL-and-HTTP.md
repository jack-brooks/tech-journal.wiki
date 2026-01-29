install command: sudo dnf install [what you need to install]

sudo means "superuser do" -> administrative command

dnf -> Dandified YUM which is a packet manager


telnet commands:

telnet [DHCP] [port]

mine: telnet 10.0.17.36 80

then enter:

GET / HTTP/1.1  ->  Host: [DHCP]  ->  hit enter twice


nc commands:

nc command to query the web server about the Methods they support:

printf "OPTIONS / HTTP/1.1\r\nHost: 10.0.17.36\r\n\r\n" | nc 10.0.17.36 80


curl command:

curl -v http://10.0.17.36/

