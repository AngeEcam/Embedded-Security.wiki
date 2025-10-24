# Flash the firmware on the Arduno Uno 

![](https://github.com/AngeEcam/Embedded-Security/blob/master/img/Arduino.png)

The first step is to upload the firmware to the Arduino Uno using the command described in this wiki : https://github.com/parastuffs/Embedded-Security/wiki



# Serial Port Connection

The Arduino Uno's hardware UART is located on pins D0 (RX) and D1 (TX), but the firmware implements SoftwareSerial on pins D10 and D11 instead. We therefore use a USB-to-UART adapter for the serial connection.

![](https://github.com/AngeEcam/Embedded-Security/blob/master/img/USB-TTL.png)

| USB-TTL | Arduino | Description |
|----------|----------|-------------|
| TX | Pin D10 | Serial transmission from the adapter |
| RX | Pin D11 | Serial reception from the Arduino |
| GND | GND | Common ground |
| 5V | 5V | 5V power supply to the Arduino |

Then connect de USB-TTL to your computer with the usb cable.

When initiating serial communication, you should obtain the following:

![](https://github.com/AngeEcam/Embedded-Security/blob/master/img/Serial_communictaion.png)

# Environment Setup
To run the analysis scripts, you need a Python environment with the required dependencies and GNU binutils installed. It is recommended to use a virtual environment (e.g. `venv` or `conda`):
```bash
python3 -m venv venv
source venv/bin/activate
```