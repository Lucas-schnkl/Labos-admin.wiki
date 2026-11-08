Authors : Lucas Schenkel and Kylian  
Use of AI : no  
Date : 7/11/26  


# Prerequisite  
For the second proxmox, we put 172.31.80.126 as the ip address
<img width="1542" height="752" alt="image" src="https://github.com/user-attachments/assets/704b4f34-d62d-433b-8e26-a84b948c76f3" />


# Network preparation
We created all the linux bridges on both proxmox. To put MTU = 9000 on the san bridges, we had to change the nic3 configuration and put MTU = 9000
<img width="1902" height="557" alt="image" src="https://github.com/user-attachments/assets/85d90e5e-7278-45f8-9ed3-71d84cd62e62" />
<img width="1913" height="453" alt="image" src="https://github.com/user-attachments/assets/df69a085-329f-4ba0-b01e-ad5bcb7fe5bf" />

To join the cluster with the seconde proxmox machine, we had to change its hostname to 'hyps12601' because the first one was aleady named 'hyps2601' and there can't be the same name multiple times in the cluster
<img width="793" height="268" alt="image" src="https://github.com/user-attachments/assets/5b78cfd2-ee27-4c9e-af63-7767a2efeeea" />

# Configuring the SAN

<img width="449" height="175" alt="image" src="https://github.com/user-attachments/assets/137eb6f0-70a8-4f90-bf8c-7fa1fb11d105" />
<img width="458" height="323" alt="image" src="https://github.com/user-attachments/assets/726bd99f-cbf7-4ffe-853a-0385024592cd" />
