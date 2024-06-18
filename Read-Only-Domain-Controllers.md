# Understanding Read Only Domain Controllers  

A read only domain controller contains a read only partial replica of the Active Directory database. Only selected users, computers and groups are replicated to read only domain controllers. 
The primary purpose of a read only domain controller is to put the domain controller in a branch office that has less physical security than a parent office. 


There are two default groups that exist in Active Directory Users and Computers: 
- **Allowed** 
  - Your account will be replicated to every read only domain controller that will be created
- **Denied**
  - Your account will never be replicated to any read only domain controller. 

# Deploying a Read Only Domain Controller 

Going into the users on the Active Directory Users and Computers; there are users named Denied and Allowed RODC. The accounts that are in either group are listed here under members. 

Server Manager > AD Users and Computers > Right click Domain Controller > Pre-create Read Only...

This will open a window to the AD Domain Services Installation Wizard. 
- This is just a mini Active Directory Deployment Wizard 
  - This will just go through generic questions such as names, site name etc.. 
- It examines the DNS configuration, a read-only domain controller can be a DNS server, it'll just make it a read-only DNS server. It can also become a global catalog. 
- When getting to the delegation window, just think of who to give permission too that would most greatly affect the team in a forward way. 
  - Hitting the properties of the RODC, you can go to password and replications. This will also affect the sites you can visit. 
There will also be a warning and a cautionary action to take when trying to delete the RODC. 
- There are two options. 
  - All passwords for user accounts that were cached on this Read-only Domain Controller
    - All the passwords will be reset into random.
  - Export the list of accounts that were cached on this Read-only Domain Controller
    - This is something that could be sent to a help desk and the help desk could help with all of the passwords that would be reset. 
