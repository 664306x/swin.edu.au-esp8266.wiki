## Communicating with the chip over a serial connection
###Recommened method; FTDI Basic Breakout 5v/3.3v Micro USB
![ftdi breakout](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20basic%20breakout%205v%203.3v%20micro%20usb%20serial.jpg)  
The FTDI is a micro USB to serial converter that enables communication with the ESP8266 (or any serial device) over Universal Asynchronous Receiver/Transmitter (UART). The FTDI will be detected as a serial device if the drivers are installed. As there is a 3.3V and 5V switch regulator to supply the power, it is compatible with the the ESP8266 that requires 3.3V.  
**Note: apply the jumper on the 3.3V side.**  
![ftdijumper](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20where%20to%20put%20voltage%20jumper.png)  
**Note: In order to communicate with the ESP8266, the GPIO0 pin IS NOT TO BE set low (by connecting to GRN) unless wanting to enter flash mode. (covered in section 4)**

If you are using the Recommended FTDI serial to USB chip, you will most likely need to install the device drivers. The ESP8266 environment installer includes these drivers, but if you still haven't installed them for whatever reason, please continue with the section 'Pre-setup (Install FTDI drivers)' below.  

**Pre-setup (Install FTDI drivers)**  
By default, windows does not have FTDI drivers installed.  
_Note: May need administrative privileges in order to install drivers_  
1. Run ‘CMD_v2.12.00_WHQL_Certified.exe’ that is provided.
2. Choose ‘Extract’ and continue till the installation is finished.
3. If installation was successful, green check marks should be shown and USB serial port should be ready to use when the FTDI is connected to a computers USB port.
![ftdidriversuccess](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20installation%20complete%201.png)  
4. The FTDI drivers have been successfully installed and can be used to communication with the ESP8266 using a terminal.  

***

_Connection wiring between the ESP8266 and a serial to USB device_  
The table shows which pins are to be connected to corresponding port  
 | ESP8266 – 12 Full Evaluation Board | serial - USB | Explanation                                        |
|------------------------------------|---------------------|----------------------------------------------------|
| TxD                                | TxD                 | Enable communications to receive and transmit data |
| RxD                                | RxD                 | Enable communications to receive and transmit data |
| GND                                | GND                 | Common ground zero voltage reference for all pins  |
| VCC                                | VCC 3.3V            | Power supply (optional if using batteries)         |  
_Note RxD to RxD and TxD to TxD!! this is due to mislabeling on the evaluation board._  

| ESP8266_01 | serial - USB        | Explanation                                        |
|------------|---------------------|----------------------------------------------------|
| RxD        | TxD                 | Enable communications to receive and transmit data |
| TxD        | RxD                 | Enable communications to receive and transmit data |
| GND        | GND                 | Common ground zero voltage reference for all pins  |
| VCC        | VCC 3.3V            | Power supply                                       |  

After ESP8266 and serial to USB device are connected, it is time to test the connection. By default the ESP8266 firmware comes with the default AT firmware which can be tested on the ESPlorer.  
1. Connect the USB cable to the serial to USB device and the computer.
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esp8266%20is%20connected%20to%20pc%20thru%20ftdi.jpg)  
2. Open the ESPlorer that is provided. Make sure the USB cable is connected to the computer so the ESPlorer can detect which COM port is available.  
3. Click on the ‘open’ button to open the port and start communicating with the device. The ‘Open’ ‘DTR’ ‘RTS’ circles should display green if in the correct mode. The output might come out as ERROR if the NodeMCU or MicroPython firmware is not yet flashed.
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esplorer%20greenlights%20and%20error%20firmware.png)  
4. Click on the ‘AT v0.20’ tab on the left panel to enter AT commands.  
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esploer%20circle%20at%20tab.png)  
5. The right panel output can be cleared by right clicking the mouse on the space or using the shortcut key Ctrl+F2.  
6. AT command can be issued to the ESP8266 by clicking the ‘AT’ button on the left hand side on the panel. This is just a hello message, and if the ESP8266 is in the correct mode the output should return with an ‘OK’ message.
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esplorer%20testing%20at.png)  
7. Congratulation, you have successfully wired and tested the connection between the ESP8266 and FTDI. The port can now be closed by clicking the ‘close’ button, and the USB cable can be disconnected from the computer. 

## Need for flashing and flashing process



## The NodeMCU Lua interpreter and API



## The ESPlorer IDE

