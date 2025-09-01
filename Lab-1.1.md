## Lab Instructions:
1. Connect router with the switches via ethernet cables (use ethernet ports on the router, not serial ports), and switches to Lab PCs (with bootable Kali thumb drives)
2. Connect a 3rd Lab PC (no thumb drive) to the router via USB Console Cable, (use Device Manager to see what COM port it is using), open putty on the workstation, under connection, enter the following:

<img width="364" height="143" alt="{6130DA45-E3E6-43EA-A015-1B9B6889B54F}" src="https://github.com/user-attachments/assets/4501405c-e0ae-4be4-a969-f7c1ef7c157c" />

Then, under session, select serial and change the COM port to the same port from earlier, then click open and hit enter.

4. (step 3 in lab instructions was just the subnet) In the terminal:
* enable
* configure terminal
* interface FastEthernet0/0
* ip address 192.168.3.1 255.255.255.0
* no shutdown
* interface FastEthernet 0/1
* ip address 192.168.1.1 255.255.255.0
* no shutdown

5. On the PCs:
* Plug the USB Thumbdrive into the PC while powered down

(I didn't finish writing everything out but we got it to work)