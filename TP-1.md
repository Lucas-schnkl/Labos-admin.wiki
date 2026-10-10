Authors : Lucas SCHENKEL and Kylian MOSTIN-VANDERPLANCK
Use of AI : no
Date : 10/9/26

# 1 Pfsense

## Pfsense installation 


We assigned each interfaces of the firewall an ip adress on the console menu in proxmox. 
Then we accessed Pfsense through the browser by entering the ip address of the Lan interface

## 1.2. Pfsense configuration of the VMs LAN

We created the vlan 226, then a new interface (opt2). We also added a new rule so the firewall lets everything pass. Finally, we created a dhcp pool going from 10.26.0.50 to 10.26.0.100 on the new interface 

After we created a password for the Lan interface, we could connect to it on the jump machine with ssh and ping www.google.com from there
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e15dba51-e757-44af-9ca9-f486ce135e71" />


# Diagrams