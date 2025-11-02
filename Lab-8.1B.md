## OSPF commands:
- Create an OSPF instance on the router with `router ospf 1` (1 is our instance number)
- Set a network on the instance with `network [network address] [wildcard mask] area 0` (wildcard mask is basically inverted subnet mask)
- Put all the networks (that are on the router) on the same OSPF instance and the same area
- Delete a network from the OSPF instance with `no network [network address] [wildcard mask] area [area number]`