Attack The Vault!

This is the vault, an Arduino Uno:

<img width="512" height="366" alt="image" src="https://github.com/user-attachments/assets/65af631a-6098-4aea-bab6-be3bc4d81a26" />

Inside the vault, there is a secret keyphrase stored.

The vault will prompt to input a password. When correctly entered, a hash of the secret keyphrase is replied, along with the associated salt.

The main objective of this lab is to learn how to perform an attack on an embedded system and then come up with an effective defense.

# Attack Tree 

# Choice and justification of the attack vector 
After a preliminary analysis of the firmware and the hardware setup, several attack vectors were considered, including glitch, side-channel, and software-level attacks.  
Initially, the goal was to interface the ChipWhisperer Nano with the target (an Arduino Uno) to perform physical fault injection and timing-based measurements. However, due to hardware limitations (Unable to communicate with the uno via serial port) this approach could not be carried out in time.
To maintain the project’s objectives and demonstrate a reproducible and verifiable exploit, the focus shifted toward a software-based attack directly on the ELF binary of the vault firmware.

This software attack vector was chosen because:
	•	It directly targets the same vulnerability that a physical attack would exploit (lack of protection and information leakage within the firmware).
	•	It remains fully reproducible without requiring physical measurement equipment.
	•	It allows clear observation and validation of the attack path and retrieval of the secret.



# Attack implementation 
## Overview
The attack is implemented as a small toolchain around the firmware ELF and a few helper scripts. The main entry point is run.py. On a macOS workstation the whole workflow is executed from the firmware directory with:
```bash
# in the folder containing run.py and the ELF:
python3 run.py
```
# Results 

# Vulnerability assessment 

# Design of a countermeasure 

# Secondary attack and improvement 

# Conclusion 


