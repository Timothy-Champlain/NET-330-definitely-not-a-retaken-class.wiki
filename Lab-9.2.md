Set up the default route on our border router with `ip route 0.0.0.0 0.0.0.0 192.168.2.1` (192.168.2.1 is the next hop IP, and in our network, is connecting to the ISP)

To send this default route to the other computers in the network, run `router ospf 1`, `default-information originate`.

Setting up BGP: `router bgp [AS_Number_for_Router]` `neighbor [ip_of_peer] remote-as [as-number_of_peer]` (that second one we will do a bunch)

Advertising networks: `router bgp [AS_Number_for_Router]` `network [IP] mask [subnet mask]`

To advertise OSPF on BGP: `router bgp [AS_Number_for_Router]` `redistribute ospf 1`

For example, on the below network:
<img width="1110" height="164" alt="{02F20BDF-F2A2-4441-A934-F5E3B65FDF08}" src="https://github.com/user-attachments/assets/d7e0a966-4647-48ad-b16c-d9d34328db48" />
- On Vermont ISP, we run `router bgp 2` `neighbor 192.168.1.2 remote-as 3` `network 192.168.2.0 mask 255.255.255.252` `network 192.168.1.0 mask 255.255.255.252`
- On Pacific ISP, we run `router bgp 3` `neighbor 192.168.1.2 remote-as 2` (there should be a pair of connection notices on Pacific and Vermont ISPs) `neighbor 192.168.3.2 remote-as 4` `network 192.168.2.0 mask 255.255.255.252` `network 192.168.3.0 mask 255.255.255.252` `network 192.168.4.0 mask 255.255.255.252`
- On Partner Co, we run `router bgp 4` `neighbor 192.168.3.1 remote-as 3` (again, pair of connection notices) `network 192.168.3.0 mask 255.255.255.252` `network 10.15.6.0 mask 255.255.255.0`