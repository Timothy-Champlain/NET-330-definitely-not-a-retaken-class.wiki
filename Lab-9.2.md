Set up the default route with `ip route 0.0.0.0 0.0.0.0 192.168.2.1` (192.168.2.1 is the next hop IP, and in our network, is connecting to the ISP)

To send this default route to the other computers in the network, run `router ospf 1`, `default-information originate`.

Setting up BGP: `router bgp [AS_Number_for_Router]` `neighbor [ip_of_peer] remote-as [as-number_of_peer]` (that second one we will do a bunch)

For example, on the below network:
<img width="1110" height="164" alt="{02F20BDF-F2A2-4441-A934-F5E3B65FDF08}" src="https://github.com/user-attachments/assets/d7e0a966-4647-48ad-b16c-d9d34328db48" />


------------------------------------------------

Advertising networks: `network [IP] mask [subnet mask]`

To advertise OSPF on BGP (while in router bgp [number]): `redistribute ospf 1`