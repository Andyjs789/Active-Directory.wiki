# Understanding Read Only Domain Controllers  

A read only domain controller contains a read only partial replica of the Active Directory database. Only selected users, computers and groups are replicated to read only domain controllers. 
The primary purpose of a read only domain controller is to put the domain controller in a branch office that has less physical security than a parent office. 


There are two default groups that exist in Active Directory Users and Computers: 
- **Allowed** 
  - Your account will be replicated to every read only domain controller that will be created
- **Denied**
  - Your account will never be replicated to any read only domain controller. 

# Deploying a Read Only Domain Controller 

- Server Manager > AD DC, 