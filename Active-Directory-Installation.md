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