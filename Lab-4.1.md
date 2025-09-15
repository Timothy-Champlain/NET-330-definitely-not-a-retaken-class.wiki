On the Distribution Layer MLS:
- Set hostname to with `hostname [name]`
- Run the command `ip routing`
- Define VLANs, e.g. `vlan 100` `name WestClinic` `exit` `interface vlan 100` `ip address 192.168.100.1 255.255.255.0`
- `switchport mode trunk`