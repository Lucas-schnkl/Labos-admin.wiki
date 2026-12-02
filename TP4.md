# Setup of the second domain controller for the first domain 

We created a new vm and promoted it as the second domain controller of the first domain. We gave it the ip 10.26.0.11 and the name DC12 :  

<img width="685" height="268" alt="image" src="https://github.com/user-attachments/assets/61cbdcaf-9849-4884-a15e-e4f1d5f85afe" />
 
# FSMO Roles 

We checked which machine had wich role withe the command ```netdom query fsmo``` :  
<img width="357" height="107" alt="image" src="https://github.com/user-attachments/assets/da471c38-fbba-4f9b-abbd-ff6143461491" />

```repadmin /replsummary``` to check that everything is ok before we start manipulating stuff :  
<img width="466" height="207" alt="image" src="https://github.com/user-attachments/assets/19f4543e-a0d2-473e-8430-981684527e36" />

# Schema Master 

To simulate a failure, we turned off DC1 and tried to create a new attribute in the schema partition with ADSI edit app :  
<img width="291" height="148" alt="image" src="https://github.com/user-attachments/assets/3a839a12-1429-4514-b22d-54a77888f609" />

This error message means that the DC12 can't do that operation because it is not the schema master.
Without the schema master role, we can't add new attributes or classes but the network still operates the same

# Domain naming Master

We tried starting "Active Directory Domains and Trusts" while DC1 was still offline and received an error message becasue the Domain naming Master was offline. So we strarted DC1 to run the software on DC12 and create a new child child domain. Then we shut down DC1 to simulate a failure and had no troubles this time  
<img width="285" height="126" alt="image" src="https://github.com/user-attachments/assets/9623c416-1b85-45fe-82b4-2d98738d55c1" />  

<img width="598" height="407" alt="image" src="https://github.com/user-attachments/assets/cae2789b-b531-4005-965d-ec188692f502" />

# RID Master

