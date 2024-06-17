# Understanding Group Policy 

Benefits of Group Policy
- Apply consistent Security Settings
- Manage desktop application settings
- Deploy application Software

4 Locations that group policies can be linked to: 
- Local 
  - Applies to local computer
    - Gpedit.msc or MMC snap-in
      - Command: Gpedit.msc lets you view the local group policy editor.   
      - Windows search: MMC and then add a snap in for a group policy object. 
  - The least common, we would have to physically go to computers and if the computer is not joined to the domain, local group policy would be the only policy of choice. 

Once you join a domain, you have 3 other policies that apply. 
- Site
  - Applies to an individual site and Active Directory
    - A site represents a physical location such as a branch of an office. 
  - Primary purpose is to allow control of replication
  - EX: Replicate Domain Controllers every 3 hours between Miami and Seattle. 
    - Create one site for Miami and one for Seattle 
    - Those sites are connected by a replication link that lets you specify the schedule of replication. 
    - The idea is that you are able to do get a certain setting because you are in office and once you leave, they don't want you to get that policy. 
- Domain
  - We can create a GPO that applies to all users and or computers in the domain, because of this, GPOs aren't normally linked to the domain level.  
  - It's common to define printers and external peripherals that everyone uses, but if you define a homepage and not every single user (CEO, Admins, Users) in that domain wants it, then you wouldn't use it.  
- OU
  - Applies to users and computers in the OU. 

# Creating GPOs 

Server Manager > Group Policy Management (> Separate Window, also open up AD Users and Computers) > Right Click "Create a GPO in this domain, and link it here."  

**Group Policy Objects**
- This is the repository for all group policy objects.
- If you make a policy in a different OU/Domain then it will appear here. 

**Editing Group Policy** 
- Shows two parts of a GPO
  - **Computer Configuration**
    - Apply each time a computer starts up, has no relationship to the user
  - **User Configuration** 
    - Applies the settings of the user when the user logs in. The configurations will always have the same settings for the user when they log in. 

> Sites are so infrequent and rare that the option to create a GPO when right clicking sites does not exist. 
Sites > Right click show sites > Click the site you want > Right click Sites > Click GPO

# Altering Group Processing Orders  

There is strength hierarchy between the GPO policies. 
- From weakest to strongest: 
  - Local, Site, Domain, OU 
    - If there is a policy onto an OU and there is another policy that is clashing with it, OU's policy would be overruling the other.

# How to manage the processing order

**Block Inheritance** 
- By default GPOs are inherited, and are defined at the domain level. 
  - Meaning that the top GPO is always placing its policies to the ones below them who are inheriting it. 
- Blocking inheritance means to essentially never inherit anything from the GPOs above them. 

To make sure that the policy is ABSOLUTE and cannot be overwritten, the policy needs to be **enforced**
- This even takes precedence over OU and even goes through *Block Inheritance* 

**Security Filtering** 
- Allows me to apply group policies to groups of users specifically.
- Normally an environment where there is a lot of Security Filtering is a sign of poorly designed structure. Normally it would be better to actually redesign the structure than to use security filtering. 

**Windows Management Instrumentation Filtering (WMI)** 
- The filter lets you evaluate software and hardware on a computer before a setting applies. 
- Uses scripts written in Windows Query Language (WQL). 
>EX: IF your computer has a 64 bit operating system and 4 gigs of Ram and Windows 10, if it does not meet this requirement than the policy will not be applied. 

 

