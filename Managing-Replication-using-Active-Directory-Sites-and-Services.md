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
    >- So the managed replication all flowed saturation on the WAN link by giving me the ability to dictate
when domain controllers should actually replicate.

# Configuring AD Sites    

You need to be an enterprise administrator to manage sites and services. 
All *Sites* need Domain controllers but Domain Controllers don't need sites. 

When Active Directory is installed, *Default-First-Site-Name* is automatically installed as well. 
- Every domain controller joined to the domain is added to that site. 

Server Manager > Tools > DNS > Forward Lookup Zones > msdcs > Domain Controller > sites > Def-First-Site-Name  
- This shows you the sites that are under the DC. 

Server Manager > Tools > DNS > Right Click Sites > Add New
- You'll get a message essentially saying that the site doesn't work without making a subnet. 
- EX: Created 4 sites mirroring the picture above with the four cities. 
  - AD Sites and Services > Right Click Subnets and click new
    - Type the Network ID in the Prefix according to the IPv4 example in the text, then choose your site you want to use it for. 
    - Now when a user logs in to request to DNS to locate a domain controller, it looks at the computers IP address and relates it back to whichever site associates with that address. 
- This completes **Service Location** 

Server Manager > Active Directory Sites and Services > Sites > Inter-Site > IP 

**SMTP** 
- This is not common anymore; this was used to buffer things in a queue. This is also mainly used for emails. 

Creating a new site link: 
- Right Click on IP into New Site Link
  - When completed, check the new site link and check properties. 
  - If both sites are correctly sited in the right box, then that means, the domain controller in both can replicate to each other. 
Cost:
- Default is 100; The only purpose of the cost is to determine a path if more than one route exists. 
When diverting off links, they cost more. To be more efficient, check the price, the speed and the traffic. 

