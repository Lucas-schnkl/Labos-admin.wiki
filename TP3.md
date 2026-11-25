Authors : Lucas Schenkel and Kylian Mostin-Vanderplanck
Use of AI : no  
Date : 21/11/26  


# Prerequisite  

We delete the ZFS storage : 

<img width="959" height="317" alt="image" src="https://github.com/user-attachments/assets/076c887f-3965-4146-a319-c40ae9211557" />

# Installation of Windows

Creation of the iso storage in the datacenter : 

<img width="1081" height="507" alt="image" src="https://github.com/user-attachments/assets/7220b194-44f0-4243-bed1-a20880975fd4" />

Installation of the ISOs : 

<img width="959" height="433" alt="image" src="https://github.com/user-attachments/assets/213a7c39-a302-4d7e-a7a7-1e6f6c3fc101" />
<img width="574" height="426" alt="image" src="https://github.com/user-attachments/assets/21c39750-b287-4847-a4a6-260fc421a241" />


We put the same password as usual for the administrator on the first windows machine and added '123' at the end

<img width="697" height="518" alt="image" src="https://github.com/user-attachments/assets/2271b55f-a509-488b-8c49-6738b7c25b89" />

The ip address of the domain controller is 10.26.0.10 

<img width="896" height="623" alt="image" src="https://github.com/user-attachments/assets/c1a3f92b-f7e7-4082-b1ab-c2abe5fd7c75" />
<img width="866" height="552" alt="image" src="https://github.com/user-attachments/assets/57a14a4a-56b7-4d11-a0c2-c25e9b92cf39" />

<img width="903" height="613" alt="image" src="https://github.com/user-attachments/assets/71cc21ce-55bc-4da5-9e96-c8888b64580c" />

Final configuration : 
<img width="1237" height="491" alt="image" src="https://github.com/user-attachments/assets/426192da-ebdb-4ffa-9a28-b75b204c6cee" />

The tests after the command `dcdiag` and `dcdiag /test:DNS` seem to be passed
<img width="896" height="720" alt="image" src="https://github.com/user-attachments/assets/98e1f7ab-fccb-4db8-9a95-6cbcab139393" />
<img width="1181" height="682" alt="image" src="https://github.com/user-attachments/assets/0cd88ff2-01da-4f57-a013-224a0421cdb6" />

The dhcp pool :  
<img width="663" height="97" alt="image" src="https://github.com/user-attachments/assets/d95c99c6-bb4f-4e69-8b3e-c852a91f8795" />

<img width="455" height="176" alt="image" src="https://github.com/user-attachments/assets/f4558c3c-1c72-4754-9346-69be98c0df25" />

The dhcp services of the first vm work, the second got his ip through theses services :
<img width="736" height="308" alt="image" src="https://github.com/user-attachments/assets/74f979c1-3fcc-4af3-8654-f7db378fd51a" />

<img width="1297" height="212" alt="image" src="https://github.com/user-attachments/assets/4af01025-f88c-460a-8283-5ddee73fd313" />
