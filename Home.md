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
run.py orchestrates a sequence of actions that transform the ELF into a small, reproducible attack pipeline:
	1.	extract readable strings from the ELF,
	2.	prioritize / clean candidate strings that look like possible passwords/phrases,
	3.	(optionally) try those candidates against the physical device over serial using test_candidates.py if a device is connected,
	4.	parse the serial log to find the target hash and salt returned by the vault,
	5.	feed the candidate list, target hash and salt to identify_hash.py which runs hashing/HMAC tests and reports a match.

## Preconditions / environment
	•	Environment Python 3 installed (you run python3 run.py).
### Required external utilities/libraries:
	•	strings command (part of macOS developer tools; run.py calls it).
	•	Python libs: pyserial if you want to use the serial probing (test_candidates.py), and optionally pycryptodome to enable
Keccak/SHA3/HMAC-SHA3 in identify_hash.py. identify_hash.py will still try standard hashlib algorithms if pycryptodome is absent.
### Files required in the same folder:
	•	run.py (main orchestrator)
	•	secure_sketch_v20251015.1.elf (the firmware)
	•	identify_hash.py, test_candidates.py (helpers)
	•	Invocation: python3 run.py from the directory above.

## Step-by-step implementation (what the scripts do)
### Strings extraction (ELF → strings_all.txt)

***run.py runs the system strings utility on the ELF:***

	•	function: extract_strings(firmware="firmware.elf", minlen=4, output_file="strings_all.txt")
	•	command executed internally: strings -n 4 <firmware> > strings_all.txt

***Result files:***

	•	strings_all.txt — all printable substrings of the ELF.
This gives an initial candidate pool (function names, messages, salts, constant keys, debug strings, etc.).

## Prioritization & cleaning (strings_all.txt → candidates_prioritized.txt → cleaned_candidates.txt)

***run.py filters and scores strings to produce a smaller candidate list:***

	•	prioritize_strings(...) scores the strings (length, char composition, english-like words, likely passwords) and writes candidates_prioritized.txt.
	•	clean_candidates(...) further normalizes/prunes the list and writes cleaned_candidates.txt

***Result files:***

	•	candidates_prioritized.txt — sorted candidate list.
	•	cleaned_candidates.txt — final candidate list used for hash identification or serial testing.
# Results 

# Vulnerability assessment 

# Design of a countermeasure 

# Secondary attack and improvement 

# Conclusion 


