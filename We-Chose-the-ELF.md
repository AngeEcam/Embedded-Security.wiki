![](https://github.com/AngeEcam/Embedded-Security/blob/master/img/elf.png)
# Attack Vector
After a preliminary analysis of the firmware and the hardware setup, several attack vectors were considered, including glitch, side-channel, and software-level attacks.  
Initially, the goal was to interface the ChipWhisperer Nano with the target (an Arduino Uno) to perform physical Power Analysis. However, due to hardware limitations (Unable to communicate with the uno via serial port) this approach could not be carried out in time.
To maintain the project’s objectives and demonstrate a reproducible and verifiable exploit, the focus shifted toward a software-based attack directly on the ELF binary of the vault firmware.

# Implementation 
The attack is implemented as a small toolchain around the firmware ELF and a few helper scripts. The main entry point is run.py.

[run.py](https://github.com/AngeEcam/Embedded-Security/blob/master/Project/run.py) orchestrates a sequence of actions that transform the ELF into a small, reproducible attack pipeline:

1. extract readable strings from the ELF,
2. prioritize / clean candidate strings that look like possible passwords/phrases,
3. try those candidates against the physical device over serial using test_candidates.py 
4. parse the serial log to find the target hash and salt returned by the vault,
5. feed the candidate list, target hash and salt to identify_hash.py which runs hashing/HMAC tests and reports a match.

# Break it yourself
Download or clone the following repository : https://github.com/AngeEcam/Embedded-Security.git

Navigate to the "Project" directory and set up a Python virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate       
```
Then install the dependencies:
```bash
pip install --upgrade pip 
pip install -r requirements.txt
```
Make sure you have binutils installed on your system:

* **macOS (Homebrew):**
```bash
brew install binutils        
```
* **Ubuntu/Debian:**
```bash
sudo apt install binutils   
```
Execute the run.py script, but remember to update your serial port configuration in run.py:

![](https://github.com/AngeEcam/Embedded-Security/blob/master/img/adaptation-fct.png)
```bash
python3 run.py 
```
# Mission: Completed

<p align="center">
  <img src="https://github.com/AngeEcam/Embedded-Security/blob/master/img/pwd.png" width="220" height="150"/>
  <img src="https://github.com/AngeEcam/Embedded-Security/blob/master/img/hash.png" width="220" height="150"/>
  <img src="https://github.com/AngeEcam/Embedded-Security/blob/master/img/mission-impossible.png" width="220" height="150"/>
</p>