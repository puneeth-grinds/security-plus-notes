# DOMAIN 1 — Cryptography

> **Cryptography** = the practice and study of writing and solving codes to hide the meaning of information from anyone who is not supposed to see it.

> **Encryption** = the process of converting plain readable text into **ciphertext** using algorithms. Encryption protects data in **all 3 states** (at rest, in transit, in use).

---

## 1. Symmetric & Asymmetric Encryption

1. Symmetric Encryption
- Symmetric encryption makes use of the same key for both encyrption and decryption 
- Sometimes also called as a private key or a shared key 
- Plain text along with mathematical operations are performed such as substitution, permutations and bitwise XOR and provides cipher text and decrypter will run the same mathematical operation in reverse with the same shared key 
- AES: 10-14 rounds of transformation will happen
- Advantage - 100 to 1000 times faster than symmetricx algorithms 
- Disadvantage - Key distribution problem, and both side requires the same key and the key should be transferred safely 

2. Asymmetric Encryption 
- A method of encyryptio in which a key pair is used instead of a single key 
- Public key is publicly distributed while the private key is kept as a secret 
- Also called as public key cryptogrpahy 
- Trapdoor function: easy to perform in one direction, exetremeley difficulat to reverse and requires a special secret information to reverse 
- Example: RSA and ECC
- Advantahe: solves key distribution, non-repudiation 
- Disadvantage: Slower and is rarely used 

3. Hybrid encryption
- Methodology where we use both symmetric and asymetric encryption 

- Example:
Online banking -When we login to our online banking, web browseer and the banking server start out perfoirming assymetirc wencrytpion where they share a small size synnetric key over open internet and once we have the key, we can switch to symmetric key 
- Asymetric encryptioon hanldes the key exchange and authetication while symmetric encryption deals with the bulk data 

- Block cupher
- Takes fixed size of plain text and convers to the same size of cipher text, padding can be added at the final block

- Stream cipher
- encrypts one bit or o ne byter at a time and generates contuinousd keystem 

