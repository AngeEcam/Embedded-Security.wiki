Attack The Vault!

This is the vault, an Arduino Uno:

<img width="512" height="366" alt="image" src="https://github.com/user-attachments/assets/65af631a-6098-4aea-bab6-be3bc4d81a26" />

Inside the vault, there is a secret keyphrase stored.

The vault will prompt to input a password. When correctly entered, a hash of the secret keyphrase is replied, along with the associated salt.

The main objective of this lab is to learn how to perform an attack on an embedded system and then come up with an effective defense.

# Attack Tree 

# Selection and Justification of the Attack Vector
After a preliminary analysis of the firmware and the hardware setup, several attack vectors were considered, including glitch, side-channel, and software-level attacks.  
Initially, the goal was to interface the ChipWhisperer Nano with the target (an Arduino Uno) to perform physical fault injection. However, due to hardware limitations (Unable to communicate with the uno via serial port) this approach could not be carried out in time.
To maintain the project’s objectives and demonstrate a reproducible and verifiable exploit, the focus shifted toward a software-based attack directly on the ELF binary of the vault firmware.

**This software attack vector was chosen because:**

* It directly targets the same vulnerability that a physical attack would exploit (lack of protection and information leakage within the firmware).
* It remains fully reproducible without requiring physical measurement equipment.
* It allows clear observation and validation of the attack path and retrieval of the secret.

# Attack implementation 
## Overview
The attack is implemented as a small toolchain around the firmware ELF and a few helper scripts. The main entry point is run.py.

**run.py** orchestrates a sequence of actions that transform the ELF into a small, reproducible attack pipeline:

1. extract readable strings from the ELF,
2. prioritize / clean candidate strings that look like possible passwords/phrases,
3. (optionally) try those candidates against the physical device over serial using test_candidates.py if a device is connected,
4. parse the serial log to find the target hash and salt returned by the vault,
5. feed the candidate list, target hash and salt to identify_hash.py which runs hashing/HMAC tests and reports a match.


## Reproducibility 
To reproduce the attack and verification steps, follow resources below:

### Wiring 

First, you need an Arduino Uno and a USB TTL. Then you can see how we connect them together.
```bash
TX USB-TTL --> Arduino D10
RX USB-TTL --> Arduino D11
GND USB-TTL --> GND Arduino
5V --> 5V Arduino
```
Important: the Arduino Uno hardware UART pins are D0 (RX) and D1 (TX). D10/D11 are general-purpose digital pins (often used for SPI / software serial), they are not the hardware serial pins but the firmware uses SoftwareSerial to reassign them.

Then connect de USB-TTL to your computer with the usb cable, you should have something like that :

![Wiring pic](https://github.com/AngeEcam/Embedded-Security/blob/master/img/USB-TTL_TO_Arduino.jpg)

After that flash the firmware on the Arduino follow the teacher’s wiki for the exact flashing procedure: https://github.com/parastuffs/Embedded-Security/wiki 
and download the project repo: https://github.com/AngeEcam/Embedded-Security.git

Next navigate in the project folder and run:
```bash
python3 run.py
```

# Results 
The attack was successfully completed.

After running the run.py pipeline, the scripts correctly extracted readable strings from the firmware ELF, generated prioritized password candidates, and tested them against the vault’s response.
The program was able to retrieve the target hash and salt from the serial log, and then used the identify_hash.py routine to identify which hashing algorithm and mode were applied to the secret phrase.

The matching candidate was found and confirmed, proving that the firmware stores sensitive data and performs hash comparisons in a predictable and unprotected way.
The found.txt output file contained the details of the successful match, including the algorithm and combination mode (salt+password, password+salt, or HMAC variant).

# Vulnerability assessment 
CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:P/CR:H/IR:L/AR:L/MAV:L/MAC:L/MAT:N/MPR:N/MUI:N/MVC:H/MVI:L/MVA:N/MSC:N/MSI:N/MSA:N/S:N/AU:Y/R:U/V:C/RE:L/U:Amber

# Design of a countermeasure 
1) Remove all plaintext secrets from firmware
Problem:
PASSWORD and secret are stored as plain strings in flash (.rodata) and are visible with strings firmware.elf.

Fix:

* Do not hardcode any password or secret in code.
* Store only a hash (digest) of the password, or load the secret from EEPROM or a secure element at runtime.
* Provision the digest once during setup (for instance, via a serial command or a provisioning script).

2) Stop printing sensitive material (hash & salt)

3) Add password verification delay & attempt limit

Problem:
No rate limiting → brute-force possible.

Fix:

* Introduce a counter (failed_attempts) and lockout after N wrong attempts.
* Add a delay (e.g., 500 ms) between attempts.


# Secondary attack and improvement 

# Conclusion 


