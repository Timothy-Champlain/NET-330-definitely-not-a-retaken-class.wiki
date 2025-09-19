## Creating Pools
First of all, please turn the service on, about half the time I spent on this lab was troubleshooting why pc0 wasn't getting DHCP and it was because I forgot to turn on DHCP on the DHCP server

Change default gateway to match the one on the VLAN for the pool, change starting IP Address to match default gateway but change the final bit to 20, 50, or 100. Make sure to change the subnet mask to the right number, and set a maximum number of users close to what you need.

## What the Server Pool Doing?
Server Pool is the default pool that cannot be deleted. Set the final bit of the starting IP to 100, and use this as the management pool.

## Configure DHCP Helper Address
`conf t` `interface vlan [number]` `ip helper-address 10.11.10.2` (or whatever the IP of your DHCP server is)