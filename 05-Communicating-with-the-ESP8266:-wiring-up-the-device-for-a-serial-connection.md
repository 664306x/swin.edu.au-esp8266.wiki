The section will show how the wiring of the ESP8266 device to a computer is done. This is required in order to;
- flash new firmware
- upload code
- power the chip when not using a battery (useful during prototype/design stage)
- helps with debugging

It will also cover how to test if the wiring is done correctly for AT firmware as it is the most common default firmware for the ESP8266 from manufacturers. The general idea is however easily applied to any firmware.

### Outcomes
- Supply power to an ESP8266 chip via USB.
- Achieve serial communication between an ESP8266 and a Windows PC.
- Issue a command on the ESP8266.

## Example USB to Serial Devices
**FTDI Basic Breakout 5v/3.3v Micro USB**
![ftdi breakout](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20basic%20breakout%205v%203.3v%20micro%20usb%20serial.jpg)  
The FTDI is a micro USB to serial converter that enables communication with the ESP8266 (or any serial device) over Universal Asynchronous Receiver/Transmitter (UART). The FTDI will be detected as a serial device if the drivers are installed. As there is a 3.3V and 5V switch regulator to supply the power, it is compatible with the the ESP8266 that requires 3.3V.  
**Note: apply the jumper on the 3.3V side.**  
![ftdijumper](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20where%20to%20put%20voltage%20jumper.png)

**Where can I get one?**  
These are cheap and plentiful on Ebay (usually from Hong Kong) for under $3. Alternatively they can be sourced in Australia for a small premium ($9) from the link below  
http://tronixlabs.com/usb-serial/ftdi-basic-breakout-5v-3-3v-micro-usb/

**Drivers**  
By default, windows does not have FTDI drivers installed. You may find them at,  
http://www.ftdichip.com/FTDrivers.htm  
_Note: May need administrative privileges in order to install drivers_   
1. Run ‘CMD_v2.12.00_WHQL_Certified.exe’..  
2. Choose ‘Extract’ and continue till the installation is finished.  
3. If installation was successful, green check marks should be shown and USB serial port should be ready to use when the FTDI is connected to a computers USB port.  
![ftdidriversuccess](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20installation%20complete%201.jpg)  
4. The FTDI drivers have been successfully installed and can be used to communication with the ESP8266 using a terminal. 

**Standard USB to serial and Voltage Regulator** 
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/usb%20to%20serial%20cable.jpg)  
![](http://cdn3.bigcommerce.com/s-vt19phz/products/964/images/1717/TO_220__42115.1402526194.1280.1280.jpg?c=2)  
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/usb%20serial%20cable%20and%20volt%20reg.png)  
Using this method you can connect directly to a USB cable, but you will need to step down the voltage. USB supplies 5V whereas the ESP8266 chips require 3.3v. This can be achieved by passing the power line through a Voltage regulator. The first pin on a volage regulator is the power in. You put source power here (in this case the power from the USB). The middle pin is ground, and the last pin is the out power, which has been reduced to whatever the voltage regular specs.

**Where can I get one?**
- Voltage Regulators can be sourced from any electronics store, but make sure to get a 5v to 3.3v such as LD1117AV33.  
- USB to serial cables can be found on Ebay by searching keywords such as "usb to serial ttl".

##Connection wiring between the ESP8266 and a serial to USB device   
This section shows how to wire up the ESP8266-1 and ESP8266-12 to a serial to USB device in order to be able to communicate the ESP8266 device with a terminal.

**Note: In order to communicate with the ESP8266, the GPIO0 pin IS NOT TO BE set low (by connecting to GND) unless wanting to enter flash mode.**

### ESP8266_12 Full Evaluation Board

The table shows which pins are to be connected to corresponding port   

| ESP8266 12 Full Eval. Board | serial-USB | Explanation                                        |
|-----------------------------|------------|----------------------------------------------------|
| TxD                         | TxD        | Enable communications to receive and transmit data |
| RxD                         | RxD        | Enable communications to receive and transmit data |
| GND                         | GND        | Common ground zero voltage reference for all pins  |
| VCC                         | VCC 3.3V   | Power supply (optional if using batteries)         | 

_Note RxD to RxD and TxD to TxD!! this is due to mislabeling on the evaluation board._


![wiring of ESP8266-12](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esp8266%20wiring%20guide.png)

### ESP8266_01

| ESP8266_01 | serial - USB        | Explanation                                        |
|------------|---------------------|----------------------------------------------------|
| RxD        | TxD                 | Enable communications to receive and transmit data |
| TxD        | RxD                 | Enable communications to receive and transmit data |
| GND        | GND                 | Common ground zero voltage reference for all pins  |
| VCC        | VCC 3.3V            | Power supply                                       |

**Additionally** the CH_PD pin needs to be high. This should be achieved by connecting it to Vcc or to be on the safe side, connecting to Vcc via a resistor.

![wiring ESP8266-1](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esp8266%20wiring.png)

After ESP8266 and serial to USB device are connected, it is time to test the connection. By default most the ESP8266 firmware comes with the AT firmware which can be tested on the ESPlorer.  

1.Connect the USB cable to the serial to USB device and the computer.  
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esp8266%20is%20connected%20to%20pc%20thru%20ftdi.jpg)  

2.Open the ESPlorer that is provided. Make sure the USB cable is connected to the computer so the ESPlorer can detect which COM port is available.    

3.Click on the ‘open’ button to open the port and start communicating with the device. The ‘Open’ ‘DTR’ ‘RTS’ circles should display green if in the correct mode. The output might come out as ERROR if the NodeMCU or MicroPython firmware is not yet flashed.  
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esplorer%20greenlights%20and%20error%20firmware.png)  

4.Click on the ‘AT v0.20’ tab on the left panel to enter AT commands.    
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esploer%20circle%20at%20tab.png)  

5.The right panel output can be cleared by right clicking the mouse on the space or using the shortcut key Ctrl+F2.    

6.AT command can be issued to the ESP8266 by clicking the ‘AT’ button on the left hand side on the panel. This is just a hello message, and if the ESP8266 is in the correct mode the output should return with an ‘OK’ message. The port can now be closed by clicking the ‘close’ button, and the USB cable can be disconnected from the computer.
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esplorer%20testing%20at.png)  

###Output:
* Able to successfully wired the ESP8266 to the USB to serial converter
* Able to test if the connection of the wiring is done successfully