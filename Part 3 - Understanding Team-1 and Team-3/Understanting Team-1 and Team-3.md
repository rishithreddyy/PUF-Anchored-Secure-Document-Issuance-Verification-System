# Part 3 - Understanding Team-1 and Team-3  

**Team 1 - PUF & Hardware Security**  
Creates the unique hardware identity and recounstructs stable secret key material.  

**Team 2 - Cryptographic Hardware**  
Implements SHA-256 and ECDSA hardware, signs credentials and verifies signatures.  

**Team 3 - Blockchain & Embedded Systems**  
Develops blockchain infrastructure, NFC reading, FPGA interfaces and credential verification terminal.  

## Team 1 - PUF & Hardware Security  

Team 1 creates the unique identity of the FPGA device.  

**What is PUF?**  
PUF stands for Physical Unclonable Function.  

Imagine two identical FPGA chips manufactured in the same factory.  
Although they have the same design, tiny manufacturing variations make their physical characteristics slightly different.  
A PUF uses these variations to generate a device-specific response.  

<img src="image.png" width="350">  

Think of it is as a physical fingerprint for an electronic chip.  

**What is an SRAM PUF?**  
SRAM stands for Static Random Access Memory.  
When SRAM is powered on, its memory cells can settle into particular 0 or 1 states depending on physical variations.  
These startup patterns can be used to generate a unique response.  

Team 1 will:  
1. Research PUF architecture and characterize SRAM.  
2. Implement SRAM PUF functionality using Verilog/SystemVerilog  
3. Extract the PUF response  
4. Analyse reliability and uniqueness  
5. Implememnt a BCH-based fuzzy extractor.  
6. Generate, store and retrieve helper data  
7. Derive crytographic key material from the reconstructed PUF response.  

**What is a fuzzy extractor?**  
A PUF response may not be perfectly identical every time the FPGA is powered on.  
For example: 
First reading: 10110110  
Second reading: 10100110  
The slight difference can cause problems if the response is directly used as a cryptographic key.  
A fuzzy extractor uses error-correction techniques to reconstruct a stable secret from noisy readings.  
BCH codes are one method used for error correction.  

**Team 1's final responsibility:** Provide reliable, reproducible PUF-derived key material to Team 2.  

## Team 3 - Blockchain & Embedded Systems  

Team 3 builds the trust infrastructure and physical credential verification interface.  

### A. Blockchain  
• Select and configure the blockchain platform  
• Develop smart contracts  
• Maintain the issuer registry  
• Maintain the public key registry  
• Manage credential revocation  
• Implement multi-signature approval for new issuer registration  
• Test smart contracts  

### B. FPGA-based embedded systems  
• Interface an NFC reader using the X-NUCLEO-NFC08A1 frontend  
• Develop an SPI master controller  
• Implement NFC reader initialization and credential extraction  
• Develop an SPI-ased display controller for th ILI9225 TFT LCD  
• Develop a physical credential verification terminal  
• Implement UART communication between FPGA and PC  
• Integrate the reader, display and communication modules  
Their final objective is to allow someone to present an NFC-enabled credential and have the system retrieve and verify it.  