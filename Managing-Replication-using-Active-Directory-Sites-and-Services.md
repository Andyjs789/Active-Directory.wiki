# AD Site Overview    

![image](https://github.com/Andyjs789/Active-Directory/assets/123623728/c91b56c1-f682-4b25-aa4c-70e2c5c57c75)

Active Directory Sites have two purposes: 
- Service Localization
  - Each state has two domain controllers which means that any of these domain controllers can authenticate any user in the domain. 
  - A concern is that that when someone from one state is getting authenticated from another state rather than the one they're in. 
    >- EX: A person from Dallas does not want to be authenticated from a person in Seattle. 
    - A solution to this would be to use Active Directory and create a site that is specific to the IP Address.
      - Each state has it's own IP and therefore when the site is constructed we will specify the network ID. Each city has two domain controllers, the main objective is to make sure the same city and the user in that city connects to one of those two always. 
- Managed Replication
  - We create site links to define when replication should occur. 
    - The default is 180 minutes and the minimum you can set is 15 minutes depending on the needs, how many changes occur, how fast the WAN link is. All of these factor in. 
    >- EX: Washington and Phoenix have a site link. If someone makes an account in Phoenix, within 180 minutes, that user will be replicated into Washington. 
    >- So the managed replication all flowed saturation on the Wan link by giving me the ability to dictate
when domain controllers should actually replicate.