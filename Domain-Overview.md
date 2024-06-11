# What is a Domain? What is a Forest?  

**Domain** 
- Is a collection of objects, including users accounts, computer accounts, and groups. 
It also serves as a replication boundary. 
- If there are multiple domain controllers, they are replicas of each other. 
**Centralized administration**
  - It would be too time consuming to individually set up each client's computer. In a domain based environment, I can make that change in one central location and have it apply to multiple users or computers. 
**Centralized authentication** 
  - No need to go to local computers to access, user accounts or manage settings, they will all be managed through the domain. 
**DNS Namespace** 
- A domain is represented by a DNS namespace. 
  - EX: Clients joined to the domain will have RTS.Local appended to the computer name. SalesPC01 would have a domain name of SalesPC01.RTS.Local. 

**Forest** 
- A collection of one or more domains with two-way trust relationships between them. 
  - An AD forest shares a common schema. 
    - Domain/Parent > Child = Tree------ Combine Both and you have a Forest.
    - Domain/Parent > Child = Tree------ Combine Both and you have a Forest.

# Domain Demo  

A machine is a member of a workshop: 
- Name of the system: RTS- CL2
- Workgroup: Workgroup 

To make this into a domain, there is one prerequisites. 
- Network Settings > Change Adapter Settings 
  - This will give a list of all the network adapters in the machine. 
- Network Settings > Change Adapter Settings > Ethernet Properties > Select TCP/IP4
  - This gives the IP address, subnet mask, and the preferred DNS address for servers on the network. 
  - You must have a valid IP configuration for your computer to be joined to the domain. 
    - An automatic IP address will most likely be obtained by the client so this should normally not be an issue. 
> If the client cannot join the computer to the domain and fails to authenticate. The #1 reason would be an incorrect IP configuration. 

Systems Properties > Change Settings > Change > Domain button click and rename > Authentication > Accepted into Domain > Reboot when prompted 

This should have allowed the client to get into the domain. 

To check if he is in just in case: 
- Command Prompt
  - Make sure that the clients name is there after users. 
  - Then type in *whoami* and the domain then the users name to solidify that they are a member of the domain. 
- Go to Active Directory Users and Computers > Users
  - Make sure that the users name is in the file.  
- Active Directory Users and Computers > Computers 
  - It will show that another computer has been added to the domain, on top of that, the name of the computer should be the same as the user's computer name. 





 