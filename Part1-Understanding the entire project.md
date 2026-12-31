**PUF-Anchored Secure Document Issuance & Verification System**  

The project is essentially about building a system that can issue digital certificates, such as college degrees, protect them against forgery, and verify their authenticity using hardware based security.  

# Part-1: Understanding the entire project  

## What problem are we trying to solve?  

Imagine that you graduated from college and receive a degree certificate.  
How does another company verify that your degree is genuine?  
Normally, the comapny might:  
1. Scan a QR code  
2. Visit college's website  
3. Check a centralised database  
4. Contact the issuing institution  

But consider these situations:  
1. Someone copies your QR code and puts it on a fake certificate.  
2. Someone modifies the information on your certificate.  
3. Someone hacks the college database  
4. Someone steals the private cryptographic key used by the college to issue certificates.  
5. Someone creates a fake issuing authority.  

These are the security problems the project aims to address.  

**The central idea is to make the authenticity of a digital certificate depend on a physically unique hardware device, rather than relying entirely on software or a centralised database.**  

## What exactly are we building?  

<img src="image.png" width="350">  

We are developing a secure document issuance and verification system with three major components.  

1. FPGA hardware - Establishes the physical identity of the issuing device and performs crypographic operations.  
2. Cryptgraphic engine - Generates, hashes, signs credentials and verifies digital signatures.  
3. Blockchain - Maintains trusted public keys, document hashes and revocation records.  

## What is an FPGA?  

<img src="image-1.png" width="350">  

FPGA stands for Field Programmable Gate Array.  
It is a programmable digital integrated circuit.  
Unlike a noraml microprocessor, where you write software instructions that execute on an existing processor architecture, an FPGA allows you to configure the digital hardware itself.  
For example, we can implement:  
• An adder  
• A counter  
• A UART controller  
• A SHA-256 hashing accelerator  
• An ECDSA cryptographic engine  
• A complete digital processor  

We describe the hardware using languages such as Verilog or SystemVerilog.  
The FPGA development tools then synthesize the description into actual digial circuits.  

### Why are we using FPGA?  

Because our project needs hardware-level security and cryptographic operations.  
Instead of performing everything in a computer program, we want dedicated digital hardware that performs the cryptographich operations.  
For example:  
A software implementation of SHA-256 runs on a CPU.  
A hardware implementation of SHA-256 is built as a digital circuit inide an FPGA.  
Team 2 will primarily work on developing these cryptographic hardware circuits.  

## What is cryptography?  

Cryptography is the science of securing information.  
It allows us to:  
• Protect information  
• Verify the identify of a sender  
• Detect unauthorised modifications  
• Establish trust between two parties  

The project uses two particularly important cryptographic techniques:  
1. SHA-256 - Hashing  
2. ECDSA - Digital signatures  

SHA-256: Creates a fingerprint of the certificate  
ECDSA: Uses a private key to digitally sign that fingerprint  
The recipient can use the corresponding public key to verify the signature.  

## What is blockchain?  

<img src="image-2.png" width="350">  

Think of blockchain as a distributed digital record book.  
Instead of keeping all trusted information in one college server, ertain information is recorded on a blockchain.  
In this project, the blockchain maintains:  
1. Public key registry.  
2. Document hash registry.  
3. Credential revocation records  
4. Issue registry  
For example, the college issues a degree certificate  
The college's FPGA crytographic system signs the certificate  
The corresponding public key is registered on the blockchain  
When another organisation receives the certificate, it can retrieve the public key and verify the signature.  
It doesn't need to contact the college directly, provided it has access to the required blockchain records and verification data.  

*NOTE: Blockchain doesn't iself prove that a certificate is genuine. It provides a tamper-resistant record of information. The cryptographic signature and trusted issuer registration establish authenticity.*  