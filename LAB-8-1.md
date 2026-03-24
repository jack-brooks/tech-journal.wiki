### MAC addressing and IPv6 correlation:

MAC Address: 0090:2717:FC0F<br>
IPv6 FE80::**02**90:27**FF:FE**17:FC0F<br>
_How did we get here?_<br>
1. Attach FE80:: to the front
2. Cisco devices "bit-flip" the 7th bit so **00 **turned into **02**
3. Insert "FFFE" into the middle of the MAC, so the **2717 **part turned into **27FF:FE17**