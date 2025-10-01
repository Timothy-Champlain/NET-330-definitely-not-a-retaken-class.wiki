For connection between two Routers, R0 and R1, where R0 and R1 have a serial connection with each other on 20.0.0.0/8, R0 is connected to a network 30.0.0.0/8, and R1 is connected to a server on 10.0.0.0/8:

Configure R0's Serial Interface with `interface serial0/0/0` `Clock Rate 64000` and `bandwidth 64`

Configure IP routes on R0 with `ip route 30.0.0.0 255.0.0.0 20.0.0.X` where X is the IP of the interface on R1, and on R1 with `ip route 50.0.0.0 255.0.0.0 20.0.0.X` where X is the IP of the interface on R0. 

To define inside and outside NAT on R1, run `interface fastethernet0/0` `ip nat inside` `exit` `interface serial0/0/0` `ip nat outside` `exit`, and create the static rule with `ip nat inside source static 10.0.0.2 50.0.0.1`