###Objective:
* Supply power to an ESP8266 chip via USB
* Achieve serial communication between ESP8266 and computer 
* Verifying connection is setup correctly
* Use and get familiar with the ESPlorer IDE

The section will show how the wiring of the ESP8266 device to a computer is done. This is required in order to:
- flash new firmware
- upload code
- power the chip when not using a battery (useful during prototype/design stage)
- helps with debugging

Most ESP8266 from manufacture, the firmware is usually AT firmware so this section will cover how to test if the connection is done correctly by issuing an AT command.   

###Technologies, Tools, and Resources used:

####For ESP8266-1
* A Computer
* 5 x Female-Male DuPont jumper wires
* 2 x Male-Male DuPont jumper wires
* A 3.3V capable Serial-USB adapter
* Micro USB to USB cable
* A breadboard
* ESPlorer IDE

####For ESP8266-12 Full evaluation board
* A Computer
* 4 x Female-Male DuPont jumper wires
* A 3.3V capable Serial-USB adapter
* Micro USB to USB cable
* ESPlorer IDE

**Drivers**  
By default, certain Serial-USB adapters like the FTDI-based adapter need driver to work, the computer needs to instal the driver manually. The way on installing the driver is shown and basically is the same for the other Serial-USB adapters that may need their own driver receptively.   

You may find the driver for FTDI-based adapter at:
http://www.ftdichip.com/Drivers/D2XX.htm   
**Note: May need administrative privileges in order to install drivers**   
1. Run ‘CMD_v2.12.00_WHQL_Certified.exe’   
2. Choose ‘Extract’ and continue till the installation is finished.  
3. If installation was successful, green check marks should be shown and USB serial port should be ready to use when the FTDI is connected to a computers USB port.  
![ftdidriversuccess](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20installation%20complete%201.jpg)  
4. The FTDI drivers have been successfully installed and can be used to communication with the ESP8266 using a terminal. 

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

The connection setup between the ESP8266-12 and the 3.3V capable Serial-USB adapter is using the male to female DuPont jumper wires represented at the figure below.

![wiring of ESP8266-12](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esp8266%20wiring%20guide.png)

### ESP8266_01

| ESP8266_01 | Direct/breadboard | serial - USB | Explanation                                        |
|------------|-------------------|--------------|----------------------------------------------------|
| RxD        | Direct            | TxD          | Enable communications to receive and transmit data |
| TxD        | Direct            | RxD          | Enable communications to receive and transmit data |
| GND        | via breadboard    | GND          | Common ground zero voltage reference for all pins  |
| VCC        | via breadboard    | VCC          | Power supply                                       |
| CH_PD      | via breadboard    | VCC 3.3V     | To enable the chip                                 |

**Additionally** the CH_PD pin needs to be high. This should be achieved by connecting it to Vcc or to be on the safe side, connecting to Vcc via a resistor.

The connection setup between the ESP8266-1 and the 3.3V capable Serial-USB adapter is using the male to female DuPont jumper wires and male to male DuPont jumper wires via a breadboard because CH_PD and VCC pin is needed to be connected to set the CH_PD to high and is fastest to achieve using breadboard for prototype represented at the figure below.

**Note** (M-M) is Male-Male cable (F-M) is Female-Male cable

![](http://artofcircuits.com/wp-content/uploads/2014/10/esp8266-3.png)
![wiring ESP8266-1](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ESP8266_1-Wiring.jpg)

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