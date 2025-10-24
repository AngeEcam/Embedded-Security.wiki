# Flash the firmware on the Arduno Uno 

![](https://github.com/AngeEcam/Embedded-Security/blob/master/img/Arduino.png)

The first step is to upload the firmware to the Arduino Uno using the command described in this wiki : https://github.com/parastuffs/Embedded-Security/wiki



# Serial Port Connection

The Arduino Uno's hardware UART is located on pins D0 (RX) and D1 (TX), but the firmware implements SoftwareSerial on pins D10 and D11 instead. We therefore use a USB-to-UART adapter for the serial connection.

![](https://github.com/AngeEcam/Embedded-Security/blob/master/img/USB-TTL.png)
