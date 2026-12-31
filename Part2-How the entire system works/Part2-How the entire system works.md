# Part-2 : How the entire system works  

The project includes five stages:  

**1. Stage 1: PUF enrollment**  
FPGA generates a device-specific response.  
Team 1 reconstructs a stable secret using a fuzzy extractor.  
Cryptographic key material is derived from it.  

**2. Stage 2: Credential issuance**  
Team 2 calculates the SHA-256 hash of the credential and signs it using ECDSA.  

**Stage 3: Credential distribution**  
The signed credential is packaged into a PDF, QR-enabled certificate, mobile wallet credential or NFC-enabled card.  

**Stage 4: Verification**  
The verifier checks the digital signature using the issuer's public key and checks blockchain records and revocation status.  

**Stage 5: Revocation**  
If a credential becomes invalid, a revocation record is added to the blockchain.  

Practical Example:  
Suppose Manipal Institute of Technology wants to issue a degree certificate to a student.  
1. The FPGA has a unique physical identity.  
2. The PUF system reconstructs the required secret.  
3. Team 2's cryptographic engine derives or receives the signing key material.  
4. The student's certificate data is passed to the SHA-256 engine.  
5. SHA-256 generates a 256-bit hash.  
6. ECDSA signs that hash using the issuer's private key.  
7. The certificate and signature are packaged and distributed.  
8. The public key is available through the blockchain.  
9. An employer receives the certificate and verifies its signature.  
10. If someone changes the certificate, the signature verification fails.  

This is the fundamental purpose of the project.  