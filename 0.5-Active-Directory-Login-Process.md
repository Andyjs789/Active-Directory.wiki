![image](https://github.com/Andyjs789/Active-Directory/assets/123623728/27faf001-d837-4f37-a812-0afe40a44d34)

When a user logs in from Client1, a request is sent to the primary DNS server. (1) 
- The specific name of the service it's actually looking for is the Kerberos Service.
  - The Kerberos Service is the authentication protocol for Active Directory. 
The DNS server has service location records for all of the domain controllers in the domain. 
- The DNS server finds that record and sends it back to the client. (2)
Now that the client computer knows the IP address of the Domain Controller, it'll contact it directly with its authentication process. (3)

Reasons for this failing would be the IP address is incorrect. 
The clients computer wouldn't have even passed the local DNS Server request. 