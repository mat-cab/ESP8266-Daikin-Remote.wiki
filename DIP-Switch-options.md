Only two options are available in rev0 of the PCB version:

# DIP Switch 3
Allows to set the debugging ON or OFF.
* If set to ON, debugging is send to the serial through the FTDI adapter. Normal serial speed is 9600.
* If set to OFF, no serial connection is made.

# DIP Switch 4
Setting it to ON allows for binary upload. Once the binary has been uploaded, it should be set back to OFF for nominal operations (otherwise the ESP8266 won't wake up after deepsleep).