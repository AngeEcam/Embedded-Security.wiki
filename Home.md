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

**This software attack vector was chosen because:**

* It directly targets the same vulnerability that a physical attack would exploit (lack of protection and information leakage within the firmware).
* It remains fully reproducible without requiring physical measurement equipment.
* It allows clear observation and validation of the attack path and retrieval of the secret.

# Attack implementation 
## Overview
The attack is implemented as a small toolchain around the firmware ELF and a few helper scripts. The main entry point is run.py. On a macOS workstation the whole workflow is executed from the firmware directory with:

```bash
# in the folder containing run.py and the ELF:
python3 run.py
```
**run.py** orchestrates a sequence of actions that transform the ELF into a small, reproducible attack pipeline:

1. extract readable strings from the ELF,
2. prioritize / clean candidate strings that look like possible passwords/phrases,
3. (optionally) try those candidates against the physical device over serial using test_candidates.py if a device is connected,
4. parse the serial log to find the target hash and salt returned by the vault,
5. feed the candidate list, target hash and salt to identify_hash.py which runs hashing/HMAC tests and reports a match.

## Preconditions / environment
* Python environment on Vs code or other installed (you run python3 run.py).

### Required external utilities/libraries:

* strings command (part of macOS developer tools; run.py calls it).
* Python libs: pyserial if you want to use the serial probing (test_candidates.py), and optionally pycryptodome to enable
Keccak/SHA3/HMAC-SHA3 in identify_hash.py. identify_hash.py will still try standard hashlib algorithms if pycryptodome is absent.

### Files required in the same folder:

* run.py (main orchestrator)
* secure_sketch_v20251015.1.elf (the firmware)
* identify_hash.py, test_candidates.py (helpers)
* Invocation: python3 run.py from the directory above.

## Step-by-step implementation (what the scripts do)
### Strings extraction (ELF → strings_all.txt)
**run.py runs the system strings utility on the ELF:**

* function: extract_strings(firmware="firmware.elf", minlen=4, output_file="strings_all.txt")
* command executed internally: strings -n 4 <firmware> > strings_all.txt

**Result files:**

* strings_all.txt — all printable substrings of the ELF.
This gives an initial candidate pool (function names, messages, salts, constant keys, debug strings, etc.).

### Prioritization & cleaning (strings_all.txt → candidates_prioritized.txt → cleaned_candidates.txt)
**run.py filters and scores strings to produce a smaller candidate list:**

* prioritize_strings(...) scores the strings (length, char composition, english-like words, likely passwords) and writes candidates_prioritized.txt.
* clean_candidates(...) further normalizes/prunes the list and writes cleaned_candidates.txt

**Result files:**

* candidates_prioritized.txt — sorted candidate list.
* cleaned_candidates.txt — final candidate list used for hash identification or serial testing.

### Serial probing (test_candidates.py)
run.py can attempt candidates over serial (this code is also provided as test_candidates.py)
**Key details from test_candidates.py:**

* Usage from the script: python3 test_candidates.py <candidates_file> [serial_port] [baud]
* Default serial device: '/dev/cu.usbserial-1130' (You need to change that part) and default baud 9600.
* It sends a candidate, waits for the vault response, and looks for ACCESS GRANTED / ACCESS DENIED messages in the serial output.

**Result files (when enabled):**

* serial_log.txt — raw serial transcript captured by the script.
* serial_summary.txt / serial_filtered.txt — filtered/summary data used later by run.py.

### Parse the serial log and extract the target hash + salt
**run.py contains parse_serial_log() and extract_hash_and_salt() that:**

* scan the serial transcript for the vault response that includes the hash and the salt,
* normalize them (hex / ascii), and return the target_hash and salt.
Why: the vault replies, on successful password input, with a hash of the secret keyphrase and the associated salt this is the core leakage that allows offline identification.

### Hash identification (identify_hash.py)
run.py calls identify_hash.py with:
```bash
call_identify_script("cleaned_candidates.txt", target_hash, salt, script_path="identify_hash.py")
```
**What identify_hash.py does (summary from the script):**

* Iterates over the candidate passwords in cleaned_candidates.txt.
* For each candidate it computes multiple hash variants and modes:
* SHA256, SHA3-256, Keccak-256 (if pycryptodome available),
* HMAC-SHA256, HMAC-SHA3 (if pycryptodome available).
* For each algorithm it checks the modes: pwd, salt+pwd, pwd+salt, plus HMAC variants (salt as key or other combinations).
* Stops on the first match and writes found.txt with details (algorithm, mode, matched candidate, line number, salt format).

**Result files:**
* found.txt — contains the discovered candidate and algorithm/mode when a match is found, or no file if none found.
* If a match is found, run.py prints a confirmation: MATCH trouvé (voir found.txt).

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


! EEPROM is not fully secure ! 
Stocker digest (hash) et pas le secret ?
* Si tu stockes le digest, l’application peut vérifier un mot de passe via calcul du KDF et comparaison constante sans jamais détenir le secret en clair.
* Ainsi, le binaire/strings ne divulgue rien utile.

# Secondary attack and improvement 

# Conclusion 


