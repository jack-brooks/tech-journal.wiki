### MAC addressing and IPv6 correlation:

MAC Address: 0090:2717:FC0F<br>
IPv6 FE80::0290:27FF:FE17:FC0F<br>
_How did we get here?_<br>
1. Attach FE80:: to the front
2. Cisco devices "bit-flip" the 7th bit so **00** turned into **02**
3. Insert "FFFE" into the middle of the MAC, so the **2717** part turned into **27FF:FE17**

Another Example:<br>
MAC Address: 5475:D0BD:90C0<br>
IPv6 Address: FE80::5**6**75:D0**FF:FE**BD:90C0<br>
***
### Local addressing:
Network I am working with:<br>
<img width="650" height="352" alt="image" src="https://github.com/user-attachments/assets/007c1e1e-5b06-4cc3-8be0-35b29353c261" /><br>
In the 1941 Router...<br>
enable -> conf t -> ipv6 unicast-routing -> int g0/0 -> ipv6 address FE80::1 link-local -> no shut<br>
This sets up a local connection on Gig0/0 so now Pc0 can ping FE80::1<br>
Since it only works locally, you can use the same steps and address for g0/1<br>
Without the "ipv6 unicast routing command. it would not work because ipv6 is off by default<br>

**THESE CONNECTIONS DO NOT ALLOW PC1 TO PING PC0**<br>
***
### Global Unicast
Gig0/0 -> 2001:DB8:AAAA:A::1/64<br>
Gig0/1 -> 2001:DB8:AAAA:B::1/64<br>

enable -> conf t -> int g0/0 -> ipv6 address 2001:DB8:AAAA:A::1/64 -> no shut<br>
int g0/1 -> ipv6 address 2001:DB8:AAAA:B::1/64 -> no shut<br>
**In each PC...**<br>
Desktop -> IP Configuration -> IPv6 Configuration -> Switch to Automatic<br>
Example of Automatic Switch on the 20001:DB8:AAAA:A::1/64 network:<br>
<img width="435" height="78" alt="{B43AE233-4DFE-4D9A-8880-C1D4666115BA}" src="https://github.com/user-attachments/assets/674e1d91-d122-4c10-817c-a9c48ae484a4" />
