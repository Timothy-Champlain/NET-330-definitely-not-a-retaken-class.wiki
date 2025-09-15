On the Distribution Layer MLS:
- Set hostname to with `hostname [name]`
- Run the command `ip routing`
- Define VLANs, e.g. `vlan 100` `name WestClinic` `exit` `interface vlan 100` `ip address 192.168.100.1 255.255.255.0`
- `interface GigabyteEthernet1/0/x` `switchport mode trunk` for the ports going to the switches

On the Edge Layer Switches
- Set hostname to with `hostname [name]`
- Define VLANs, e.g. `vlan 100` `name WestClinic` `exit` `interface vlan 100`
- `interface GigabyteEthernet1/0/1` `switchport mode trunk`
- `interface FastEthernet0/1` `switchport mode access vlan [number]`

On the PCs
- Assign default gateway as the IP address of the VLAN (distribution layer)
- Give an IP that is on that network