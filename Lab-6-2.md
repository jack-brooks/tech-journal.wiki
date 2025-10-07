Using Packet Tracer we connected 3 different LANs each with their own router and connected those with Serial DCE cable(?). 

We didn't use any new commands but I ran into a lot of trouble when connecting the routers.
The main issue was that I forgot to assign the default gateway for the router's IPs. I also did not match the clock speeds in the config tab and did not assign the 192.168.1.0 network to the Foster router's RIP. It was an easy fix once I found the issue but it was driving me crazy that the Joyce and Skiff connection was working but nothing with Foster was.