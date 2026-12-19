# Domain 2 - Indicators of Compromise 
- A pience of forensic evidence that says a system, a network or an account has been breached or compromised 

## 1. Hash IoC's
- Hash is a cryptographic fingerprnt of a file, a single bit changed in a file can change the hash in a significant way 

1. MD%
- Message digest 5 
- 128 bit hash digest and 32 bit hexadecimal string 
- Cryptographically broken, but is used for malware identification 

2. SHA-256
- 256 digest hash digest and 64 bit hexadecimal string 
- It is used by modern appplications 

- When a new ransomware variant is discovered, the sample of those malware are obtained and calculate the MD5 and SHA 256 Of thise files and publish them as IoCs, defenders search for those hashes in their env and then confirm if they have been attacked or breached

- Hashes are also used for checking the integrity of the file hashesh