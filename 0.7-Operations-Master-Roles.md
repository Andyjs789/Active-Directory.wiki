# Operations Master Roles  

AD uses a Multi-master replication model for object level replication.
- This means that I can create a user account, a computer account, a group on any domain controller, and it will replicate it to other domain controllers. 

At the forest level, there are two operations masters: 
- **The Domain Naming Master**
  - Responsible for all additions and removal of domains within the forest.
  - If the domain naming master domain controller is not online, you will not be able to remove or add a domain from the AD forest. 
- **Schema Master**
 - Only domain controller that holds a writeable copy of the schema. 
   - The other domain controllers within AD forest will store a read only copy of the schema. 

Within each Active Directory Domain we have three masters: 
- **Relative Identifier (RID) Master**
  - Responsible for allocating blocks of IDs to other domain controllers within the forest, keeping everything in uniformity
  - Each time a user, object, computer, security group, is created, a CID is generated for that object.
    - Connection Identifier (CID) 
      - A unique identifier used in computer networks to distinguish one connection from another allow devices to communicate with each other. 
    - Within the CID is a part that is RID, if the RID master were to go offline, eventually the amount the RID pool would exhaust, which would make it so that AD could no longer create security objects. 
- **Infrastructure Master**
  - Responsible for updating objects that have references in other domains within the forest. 
    - EX: If there are members in domain one and it has members from domain two as well, the responsibility of the infrastructure master is to keep the group membership current and updated within the domain. 
- **PDC Master**
  - Responsible for time synchronization. 
    - If the time is wrong on the PDC master, it will be wrong on every client in the domain. 
    - There is a five minute time window for the time to be in sync, if not, the users will get an error message stating that the client and domain have different times. 
  - Responsible for keeping passwords up to date. 
    - When a password changes, it is immediately replicated to the PDC master; if the PDC master has the most current password, the user would be able to authenticate. 

# Operations Master Management  

Server Manager > AD Users and Computers > Right click RTS.LOCAL > Operations Masters..

Finding and Changing: 

**Domain Naming Master** 
- Server Manager > Tools > AD domains and trusts > Right Click AD Domain and trust > Operations Master
  - The change button will be open when you select operations master. 

**Schema Master** 
- Run > MMC > File > Add/remove snap-in > Select AD Schema > Ok > Right Click Schema > Operations Master 
  - To get the schema into the console, run the DLL file: regsvr32schmmgmt.dll 
    - To remove: regsvr32 /u schmmgmt.dll (unregister) 

If the Schema or the PDC were to fail, the transfer to pass control would fail, the next step would be to seize the role. 
**Siezing roles**
- CMD > *ntdsutil* > *activate instance ntds* > *roles* > *help* but without help, this is where you enter commands to seize roles 
  - *ntdsutil* 
    - A command line tool for managing Active Directory 
  - *activate instance ntds*
    - Binds the ntds utility to your AD database. 
  - *roles* 
    - Manage NTDS role owner tokens
    - Lauches into FSMO maintenance 
  - **Flexible Single Master Operations (FSMO)** 
    - Often used to describe operations masters. 