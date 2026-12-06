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

We turned off DC1. After that, we created en accounts in DC12 without error thanks to the local pool of 500 RID. We changed the password of the account "User 10" to check if it changed in DC1 when we turn on it and if we saw the ten accounts we just made.   
<img width="815" height="507" alt="image" src="https://github.com/user-attachments/assets/0118d993-5587-4d81-89be-58dadef9953b" />

# PDC Emulator 

Verified that DC1.labo-admin.lab held the **PDC Emulator** role using netdom query fsmo. Shut down DC1 in Proxmox to simulate an outage of the PDC Emulator. Opened **Active Directory Users and Computers** (dsa.msc) on the secondary Domain Controller (DC12.labo-admin.lab) and reset the password for user10 (User 10 U10. Test`). Powered DC1 back on and verified password propagation using PowerShell (Get-ADUser -Identity user10 -Properties PasswordLastSet).    
#### Observations
* While DC1 was turned off, resetting the user's password on DC12 succeeded locally without error, but urgent replication to the PDC Emulator could not occur until DC1 came back online.
* Once DC1 restarted, standard Active Directory replication synchronized the updated password hash and the PasswordLastSet timestamp onto DC1.

#### Why might password changes fail?
* **Cross-DC authentication delays:** The PDC Emulator acts as the authoritative source for password updates. When a user changes their password on a secondary DC, that DC normally forwards the change immediately via urgent replication to the PDC Emulator. If a user tries to log in on a workstation authenticated by a third DC that has not yet replicated the change, that DC forwards the authentication request to the PDC Emulator. If the PDC Emulator is offline, authentication with the new password fails until regular replication completes.
* **Administrative tool defaults and account lockouts:** Management consoles target the PDC Emulator by default when modifying accounts or GPOs; if it is unreachable, administrators must manually retarget another DC or the operation fails. Account lockout processing is also centralized on the PDC Emulator.    
<img width="713" height="141" alt="841abd94-7d2c-4a65-b2b2-73c08042feb5" src="https://github.com/user-attachments/assets/4ae533e1-9627-4531-aa77-a74074d34861" />

# Infrastructure Master 
#### Steps Performed
1. Confirmed DC1.labo-admin.lab held the **Infrastructure Master** role via netdom query fsmo.
2. Shut down DC1 in Proxmox to simulate an outage of the Infrastructure Master.
3. Opened **ADSI Edit** (adsiedit.msc) on DC12 and inspected the CN=Infrastructure,DC=labo-admin,DC=lab container (fSMORoleOwner attribute) as well as domain object attributes.

#### Observations & Explanation
* **What do you see?** While DC1 is turned off, DC12 continues to operate normally within the local domain, and ADSI Edit still lists DC1 as the fSMORoleOwner for the Infrastructure container. In a single-domain forest, no cross-domain object references exist.
* **Why might references to moved objects not be updated correctly?** In a multi-domain forest, when a user or object from Domain A is added to a group in Domain B, Domain B creates a local placeholder called a **phantom object**. The **Infrastructure Master** is responsible for comparing its local domain data with a Global Catalog and updating these phantom references whenever an object in another domain is moved or renamed. If the Infrastructure Master is offline, cross-domain group memberships and object references become stale and fail to update until the role holder comes back online.

<img width="544" height="356" alt="image" src="https://github.com/user-attachments/assets/48f41b25-2283-4170-b22f-ef0414787435" />


# FailOver

#### Procedure to Transfer FSMO Roles
1. Powered DC1 back on in Proxmox and verified that both Domain Controllers (DC1 and DC12) were online and replicating properly.
2. Opened **PowerShell as Administrator** on the target Domain Controller (DC12).
3. Executed the transfer cmdlet to gracefully move two FSMO roles (RIDMaster and PDCEmulator) from DC1 to DC12:
   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity "DC12" -OperationMasterRole RIDMaster, PDCEmulator

<img width="1024" height="583" alt="1da303f6-ec52-4bc9-929f-3ac202e044df" src="https://github.com/user-attachments/assets/febc3753-27b8-4eda-aa3f-c2c01c9c6d44" />
