# Forest and Domain Functional Levels  

The largest difference between level so functional levels are the functions you can do. 
The list is additive, meaning that each new version adds more features or capabilities over the previous one. 

Functional levels determine the available Active Directory Domain Services (AD DS) domain or forest capabilities. They also determine which Windows Server operating systems you can on domain controllers in the domain or forest. 
- Functional levels are selected when a new forest is deployed, letting administrators set both the forest functional level and the domain level. A domain functional level can be higher than the forest functional level but not vise versa. 

Difference between domain and forest functional levels: 
The primary difference between the two is scope. 
- An AD domain is a logical grouping of objects within a single network domain, such as "mycompany.com." A domain can operate two or more domain controllers for AD replication and load sharing.
- An AD forest is a collection of two or more domains organized to represent an entire enterprise. For example, a forest can include a U.S.-based domain, such as "mycompany.com," and another domain for a European facility, such as "mycompany.co.uk."

Currently 2016 is the most current version. 

# Managing Functional Levels  
    
Server Manager > Tools > Active Directory Administrator Center > Click RTS (Domain) > On the right side it has options to raise the levels of both domain and forest

- **Active Directory Administrative Center** 
  - A graphical tool that executes PowerShell on the back end. 
    - The bottom of this tool has a PowerShell History. 
      - Only records the session that you are currently in. 
