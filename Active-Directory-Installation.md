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

When entering the password after the reboot of completing Active Directory; it will be the same password as was used in the installation process of the OS. 
- When building the Domain Controller in the forest, it takes the local account and password from the installation and elevates it to Enterprise Admin; this is why the password is from the installation of the OS. 

To verify that the installation was successful: 
- Check that the tools open properly under the tabs. 
  - **AD Users and Computers** is the most common
    - Daily administrations take place 
      - Make sure to see your server/name
    - **Event Viewer** 
      - Look for *Directory Service* under the *Applications and Services Logs* 
        - This is the log for Active Directory itself.
          - Just make sure no errors show up. 
>NOTE: DNS is automatically installed during the installation of AD. Therefore, warnings and logs that state that DNS cannot be reached are of no concern because it is now made and installed. 

  - **DNS** tool 
    - Click your Domain, then click *Forward Lookup Zones* 
      - **_msdcs** This is Microsoft Domain Controller Services.
        - This is always a constant. 
        - _msdcs > DC > _TCP > this will have kerberos and ldap; **Service Location Records** or **SRV.**  
          - In every domain controller. Make sure these files exist. 

We can also browse ourselves. 
- Going into 'run' we will type in \\(domain w/o extension)-DC1
  - Shows NETLOGON and SYSVOL
    - **NETLOGON:** Authenticates when users try to log in. 
    - **SYSVOL:** This contains all policies and scripts of the AD. 

## Installing Active Directory using PowerShell  

>NOTE: Hitting Tab completes commands. 

Command: 
- **Install-WindowsFeature ad-domain-services** 
  - Installs AD role. 
  - The role will be installed but the machine is not yet a domain controller. 
- **Get-WindowsFeatures** 
  - It will show every role that is installed. 
  - It will either say Installed or Available.
    - If it's available then it means the files are on the disk so you don't have to have a DVD to download. 
- **Install-ADDSDOMAIN**
  - Creates a new Active Directory Domain
- **Install-ADDSDomainController -DomainName rts.local (domain) -SiteName default-first-site-name (Auto created) -installDNS** 
  - Promotes the server to become a Domain Controller and installs an additional Domain Controller into your local domain. 
  - If you didn't add a sitename; because that site is created when first installing AD, it will automatically default to that site. 
  - It will ask you for a Safe mode Admin Password
    - It is the same idea of how this is the password that is unique on every domain controller and is necessary when force logging in with a restoration process.  



