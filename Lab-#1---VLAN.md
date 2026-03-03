2 switches with 2 pcs connected to each (4 total)

First VLAN: 10 - 10.0.10.0/24

Second VLAN: 20 - 10.0.20.0/24

VLAN database in each switch:<br>
add 10 and 20 with corresponding network names (engineering, cyber, etc.)

default gateways: 10.0.x0.1

connect the two switches via trunk gigabit <br>fast ethernet should remain access, with the right VLAN per port

for wifi:<br>
add access point to one of the switches, can also be access not trunk<br>
connect 2 laptops after switching their ethernet parts for internet parts<br>
set up ssid on access point on port 1<br>
on laptops, go to desktop -> pc wireless -> connect -> refresh<br>
set up ips and all that good stuff

subnet cheat sheet:
<img width="860" height="1216" alt="image" src="https://github.com/user-attachments/assets/d09531d6-9857-4e22-a1f6-2255607c7af6" />
