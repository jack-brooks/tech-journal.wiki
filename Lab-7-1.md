


Useful Info:

To save info to start up, in CLI for the router type "end"->enter->enter->"copy run start"->enter->enter

Subnet masks:
- /20 255.255.240.0
- /21 255.255.248.0
- /22 255.255.252.0
- /23 255.255.254.0
- /24 255.255.255.0
- /25 255.255.255.128
- /26 255.255.255.192
- /27 255.255.255.224
- /28 255.255.255.240
- /29 255.255.255.248
- /30 255.255.255.252
- /31 255.255.255.254
- /32 255.255.255.255

The problem with router-to-router pings not working was that I had to make static routes

format: ip route [other routers network] [subnet mask] [other routers ip]

"if i get a ping going to [other routers network] send it to [other routers ip]"