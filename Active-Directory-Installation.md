*Active Directory Install*  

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

*Active Directory Installation Demo*  

The password that was set when the installation completes is the same password you're logging into the windows with. 

- Open server manager through the start menu
  - ![image](https://github.com/Andyjs789/Active-Directory/assets/123623728/0c309290-2fd7-46ba-81c2-c5f1bf95cb72)
- Go to *Local Server* 
  - If you want to change the name of the computer name, you can just click the name and change it. 
>**Domain Controllers cannot have a Dynamically assigned IP addresses, so you cannot have it from a DHCP Server** 
