Set up the default route with `ip route 0.0.0.0 0.0.0.0 192.168.2.1` (192.168.2.1 is the next hop IP, and in our network, is connecting to the ISP)

To send this default route to the other computers in the network, run `router ospf 1`, `default-information originate`.

