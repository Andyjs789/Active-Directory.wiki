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
dshkjafhjkdls a 





 