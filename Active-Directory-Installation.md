# Active Directory Install  
## AD Install  

**PowerShell**
- Install-WindowsFeature AD-Domain-Services
  - Will install the server role for active directory domain services
- Install-ADDSDomainController
  - Will allow configuration of the server as a domain controller using PowerShell commands

**Server Manager** 
- Add roles and features 
- Once the role is installed, you still have to configure the machine to become a domain controller. 
  - In server manager, you should have a link you can click on that will promote the server to be a domain controller. 

If you want to perform an unattended install; DCPromo/Unattend: <path> 
- DC promo can only be used as an answer file. 
  - To get an answer file created: 
    - At the very last screen of the Active Directory installation Wizard, click view script.
      - This will give you a PowerShell script of all the installations you've accepted.
        - Save that script, go to your place of work, then run it specifying where the script was saved, it would automate the installation with no way of administrative errors. 

## Active Directory Installation Demo  

The password that was set when the installation completes is the same password you're logging into the windows with. 

- Open server manager through the start menu
  - ![image](https://github.com/Andyjs789/Active-Directory/assets/123623728/0c309290-2fd7-46ba-81c2-c5f1bf95cb72)
- Go to *Local Server* 
  - If you want to change the name of the computer name, you can just click the name and change it. 
>**Domain Controllers cannot have a Dynamically assigned IP addresses, so you cannot have it from a DHCP Server** 
- Check on Ethernet (Name of the network adapter) and make sure it's a static address.   
  - IF NOT: Click the current DHCP connection it currently has, then go through *properties*
    - There should be a TCP/IPv4 option, hit *properties* again. 
      - Enter your own IP address instead of obtaining one automatically. 
- **Installing Roles and Features** 
  - During the *Server Selection*, don't be concerned with the IP Address if you've already changed it to a static IP address and it hasn't updated. 
    - To make sure the IP Address is correct, just refresh the server. (Normally has a 10 min refresh window). 
  - Within *Server Roles,* the role we need to install to make a domain controller is **Active Directory Domain Services**  
  - **AD DS** Is just informative, no configuration changes.

## Domain Controller Promotion  

Doing everything above does not make it into a Domain Controller as you have to promote it. 
There WILL be a notification that will tell you to promote after completing above. 

**Active Directory Domain Services Configuration Wizard** 
- **Deployment Configuration** 
  - **Add a domain controller**
    - This will add a replica of an existing domain controller into an existing domain. 
      - EX: Opening a new location and wanting a domain controller in that location
  - **Add a new domain to an existing forest** 
    - To create a child domain or a new domain tree in the existing forest. 
  - **Add a new forest**
    - Starting from scratch
    - Also the option you want to select for creating a new Domain Controller. 
- **Domain Controller Options** 
  - **Forest Function Level** 
    - Your Forest Function level has to be the oldest OS that you run on a domain controller. 
      - You have options such as 2008, 2012, etc.. If you choose 2012; any domain that is added later **MUST** be 2012 or a newer operating system.  
      - This **ONLY** affects domain controllers. But they cannot run an OS older than what you select here.
  - **Domain Function Level** 
    - This cannot be lower than the Forest Function Level 
  - **Directory Services Restore Mode (DSRM)** 
    - This is to restore Active Directory. This password is unique to every domain controller. 
  - **Additional Options** 
    - The netBIOS name is the Domain Name without the extension. 
  - **Paths**
    - They all default to C:

At the end preview, there is a button that shows the script. 
To copy and use the script would automatically install AD with the same options as selected. 

## Verifying Installation of AD  


