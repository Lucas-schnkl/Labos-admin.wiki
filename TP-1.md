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

# 2 Proxmox

## 2.3 Installation of the first hypervisor 

We turned on the first vm (hyp2601). For the installation process we put 172.31.80.26/24 for the ip address and 172.31.80.254 for the dns and the gateway and hyps2601.lab.ephec-ti.be as the FQDN. To access the proxmox GUI through the jump we simply put the https:172.31.80.26:8006 in the browser. The username is root.

To create the vmnets bridge we did not attach to it any ip address but and we linked it to the physical interface nic1 which is connected to the 'stuVmNet' networks.
<img width="593" height="328" alt="image" src="https://github.com/user-attachments/assets/04590257-a86c-443f-8e72-88ac7cebfd8d" />

We then created a volume to store the vm disks
<img width="703" height="382" alt="image" src="https://github.com/user-attachments/assets/17919ba6-56e0-4a96-9ccf-7ae700bbbf9c" />

To install vms, we downloaded an iso image using this link `https://cdimage.debian.org/cdimage/archive/13.1.0/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso`  

## 2.5. Validation of your Proxmox hypervisor

To check the vlan onfiguration, we will create a vlan in the Proxmox GUI and try to join the StuVMNet gateway
<img width="593" height="306" alt="image" src="https://github.com/user-attachments/assets/a0eda927-8c38-4eaa-907c-5f4643df5dc4" />

<img width="1209" height="669" alt="image" src="https://github.com/user-attachments/assets/c8e5c283-ce73-419f-8ba1-2de650aa7f27" />

## 3. Config
<img width="1140" height="847" alt="image config" src="https://github.com/user-attachments/assets/eadd00ec-a783-403b-b691-c6656cd67df4" />


