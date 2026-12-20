# Domain 4 - Network defenses 

- The set of controls that monitor network and keep attackers out of the org

## 1. Network Segmentation 
- The process of dividing a single flat network into smaller, isolated xones and then enforcing strct rules about which zones are allowed to talk to each other 

1. VLANS
- Virutal local area network
- Logical broadcast domain on layer switch 2 
- Single switch can be microsegmented to different zones or domains 

2. subvnets
- Layer 3 segmentation 
- Breaking IP ranges into smaller subnets 

3. Screened Subnets/ DMZ
- Isolated network segments that sits between trusted internal network and untrusted internet 

4. Security groups
- Cloud native way of making microsegmentation in cloud
- A kind of firewall