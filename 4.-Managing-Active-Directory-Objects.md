# Managing User Accounts  


In Active Directory Users and Computers, you can manage and add new users. 
- Add to a specific group
- Disable accounts
  - Long vacation or temporary leave 
- Reset Password!
  - Both options where you force the password to be changed during first log in is available as is forcefully unlocking someone's account that they have been locked out of. 
>NOTE: It's well known that a user with an underscore _ is a template account use to be copied over and over.
>  - When there is a template account for specific groups, the groups they a member in will also be copied. New user from a _SalesUser will automatically be in the sales group because _SalesUser was a part of it.  

###  Tools: 
- **Active Directory Administrative Center**  
  - There is normally a lot of overlap with this tool and the *AD Users and Computers* where you can add and modify members here to the same results. 
    - One of the main differences when adding a member is the layout. There is a lot more information shown here that would normally be the properties of the user. 
  - A **HUGE** difference here is that when modifications are made, you can click the arrow expansion tool near the bottom in the users container and it will show every modification that has been done with a time stamp in PowerShell history way.


# Managing Computer Accounts  

In AD, computer accounts are required for the computer to authenticate to the domain. When the computer starts up, the computer contacts a domain controller and performs authentication very similar to user level authentication. 
The computer account itself has a password with a domain controller; only if that is successful can a user then authenticate from the computer with their username and password. 
The computers themselves show up in the computers container under AD Users and Computers. 

**Resetting Computer** 
- This will severe the connection from the physical computer and the object in AD. Once it's reset, all that needs to be done is the computer needs to be rejoined with the domain again. 
  - This is a necessary routine for those who have expired passwords passing the allotted time the password is still authentic. 

- When joining a computer to the domain, the only thing that you have to make sure of is the IP address.
  - Command Prompt (cmd) > ipconfig /all 
    - Under 'Ethernet Adapter Ethernet' you will see your IP address (IPv4), DNS, DHCP and a lot more. 
  - Control Panel > System and Sec > System > Change Settings > Change > Select Domain and type in Domain name. 

Having new computers not go automatically into the computer container, but a newly created one. 
- Command Prompt > Redircmp "OU=New computers, DC=RTS, DC=Local" (Redirect Computer) 
  - OU = Organizational Unit
  - DC = Domain Component 
    - Each part of your domain name is a separate component which is why RTS and Local are separated. 


# Managing Groups Types and Scopes  

**Group Types** 
- Distribution: Used for mass email, literally its only purpose.  
  - When a distribution group is created, it doesn't create a SSID so there is no way to utilize it. 
  - Normally you would not use distribution unless you're using Microsoft Exchange or 
- Secure: Assign permissions. 
  - When choosing the security button option when creating a group,                                                                                    

When creating a group, these are the 3 scopes to choose from: 
- Domain Local: 
  - Can be assigned to Domain Resources
    - Can only be assigned permissions to shared folders or other resources in the same domain the group is create in. 
    - Members of this group can come from anywhere in the forest
- Global: 
  - Can only contain Domain members
    - The global group can be assigned permissions to forest resources

![image](https://github.com/Andyjs789/Active-Directory/assets/123623728/4e0ed316-a767-440a-8586-5f903991f8ce)
- In this picture: 
  - LanTek.Com wants to share with some of the SA.RTS.Local users. 
  - Creates a domain local group with LanTek. 
    - This now means that this group can share its resources within the domain. 
  - Creates a Global group with the SA.RTS.Local.
    - This can only be done with groups within the domain which it is, and now allows it access Forest resources. 
  - After creating both of these, we will make the *Global Group* a member of the *Domain Local Group*
    - This is possible because the requirement for *Domain Local* is that any member within the forest can be given permission to join. Now the read permissions that the *Domain Local* has, now is also applied to the *Global Group.* 
>NOTE: Remember the phrase: **Domain Local Resources**
>  - Wherever the resource is, has to be a domain local group. 
>  - All the users that **REQUIRE** access will blindly be *Global Groups*. 
>  - User accounts > into Global group > added to Domain Local > Permissions to Domain Local 

- Universal: 
  - Can assign permissions to forest resources and can contain forest members. 
    - The down side is that it is larger than a single Active Directory. 
      - This group cannot be stored in Active Directory Domain Services, instead the membership is in a global catalog.
        - This means that every time the user authenticates, a global catalog has to be queried. 
  - The only domain controller that is required to be a global catalog is the first domain controller in the forest. 
    - All other domain controllers being a global catalog is optional. 
      - It's because the more global catalogs that are made the replication that needs to happen. 
        - One change to a name or address and the replication has to go to every global catalog. 
          - Essentially a forest level replication. 
![image](https://github.com/Andyjs789/Active-Directory/assets/123623728/383d9ad1-99ad-4e8a-ae5f-f5a76895aa14)
- In this example: 
  - We see that Chicago is the only domain controller with a global catalog while a user is trying to connect through SF. 
  - The user wouldn't know if they are a member. When they try to authenticate, the domain controller in SF knows that they employ universal groups, SF needs to query Chicago. 
  - If there is any kind of failures along the way to ask for authentication, the authentication process will fail. 
>: If the authentication fails, but log in is still accepted; that is a huge problem where they are gaining access into resources that have been explicitly denied too. 


# Active Directory Containers    

Active Directory Containers gives us a way to organize Active Directory Domain Structure. 
Two types of Containers:
- **Container**
  - Containers by name cannot have group policy objects linked directly to them. 
  - They are made by default and cannot be deleted
  - They also serve as the default location for newly created objects, primarily user accounts and computer
- **Organizational Unit (OU)** 
  - Can have group policy objects linked to think and organization units allow for administrative delegations. 

>**Active Directory users and computers containers are defined by a folder icon that is blank inside, while Organizational Units have a book icon in the center of that folder.**
>**When you promote the server to domain controller, its account is placed in this OU. The Default Domain Controller Policy is linked to this OU.** 


# Creating and Managing OUs 

Server Manager > AD Users and Computers > Click on the folder with the box in it on the menu bar on top 
OR
Server Manager > AD Users and Computers > Right click and hit OU
- There will be a checkbox for accidental deletion automatically checked. If you want to delete this, you must go back in and uncheck the box. 
  - To do this, view > advanced features > right click OU > properties > Object > Uncheck box
    - Without going through the advanced features, the properties options won't have the checkbox. 

You can create child OU into the OU you already created. These child OU's can have independent policies. 

EX: 'Boston' POU (Parent) > 'Desktop' COU (Child OU) > 'Laptops' (COU)  
Created a new group within Boston called HelpDesk. 
- Giving permissions for group Helpdesk to be able to reset passwords. 
  - Right Click on Boston > Delegate Control > Add Helpdesk > Choose your delegations > 
    - There is a Create a custom task radio button: This could be useful because one of the delegations is to create and delete users. But if you wanted to just delegate the power to only create and not delete than a custom delegation would be ideal. 

EX: Entering into an Active Directory that has already place delegations. 
- If you go into 'Boston' and see properties, you will again not see anything that was delegated, so, we do what we did last time first. 
  - View > Advanced Features > Right click Boston properties > Security > Choose which group you want to look into > Scroll down to see if they have Special permissions checked > hit advanced on the bottom 
    - This will show you all the delegations. 
If you want to restart and start clean, there is the restore default button as well. 


Command: 
- **DSACLS /?** 
  - This will give you delegations that you could input through commands. 

