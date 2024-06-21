# Understanding Trust Types  

**Forest Trust** 
- A trust between forests 
  - A trust like this would be made if the company bought another company. 
**External Trust** 
- A trust between domains
  - Where if not every single piece of detail was needed to be shared, normally this is the route to go. 
**Kerberos Realm** 
- A trust with a Unix Domain
  - If you wanted to create a trust between a Unix Domain and your Windows Domain. 

![image](https://github.com/Andyjs789/Active-Directory/assets/123623728/08706dfc-cd35-460c-82c0-3cbef0487180)

To make a trust: 
- Go into Active Directory Domains and Trusts and create one. 
  - With an external trust, only the two domains that you want connected would be able to share the resources. 
You're able to only have trusts go one way if you know that one company does not need any information from the other. 

# Create a Trust    

Active Directory > Tools > DNS > Conditional Forwarders > Right click new > Add the DNS Domain > Go To the other server you want to connect to > Repeat steps, change the DNS

To make sure the connection worked.
- CMD and ping the fully qualified domain name of a server in that domain. 
  - If the connection was to anything in local, it would've just given an error message. 

You must obtain the IP address of the DNS server in that domain to share. 