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

Most ESP8266 comes from manufacture with stock AT firmware. This section will cover how to test if the connection is done correctly by issuing an AT command.   
## ESP8266-01
###Technologies, Tools, and Resources used:
* A Computer
* Cables
* A 3.3V capable Serial-USB adapter
* Micro USB to USB cable
* ESPlorer IDE

### ESP8266-01 Connectivity Guide  
**Installing drivers for serial to usb adapter**    
By default, certain Serial-USB adapters like the FTDI-based adapter need driver to work, thus you needs to instal the driver manually. The way of installing the driver is shown and basically is the same for the other Serial-USB adapters that may need their own driver receptively.   

A common type uses the FTDI chipset. You can verify if you are using one by reading if 'FTDI' is printed on the board or microchip. You may find the driver for FTDI-based adapter at:
http://www.ftdichip.com/Drivers/VCP.htm   
**Note: May need administrative privileges in order to install drivers**   

1. Download the driver for your platform. For Windows, as of 14/05/2015 the latest available version was 2.12. Run ‘CMD_v2.12.00_WHQL_Certified.exe’   
2. Choose ‘Extract’ and continue till the installation is finished.  
3. If installation was successful, green check marks should be shown and USB serial port should be ready to use when the FTDI is connected to a computers USB port.  
![ftdidriversuccess](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ftdi%20installation%20complete%201.jpg)  
4. The FTDI drivers have been successfully installed and can be used to communication with the ESP8266 using a terminal.  
5. Open control panel / hardware and sound / device manager, expand the section Ports (com and lpt).  
6. Find USB serial port (com_) where _ is a number. Make note of this com port number. If you dot see USB serial port (com_), then verify the driver installed correctly, and that the FTDI board is plugged into the pc via micro USB.   
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/DeviceManager.jpg)

**Connection wiring between the ESP8266-01 and a serial to USB device**   
This section shows how to wire up the ESP8266-1 to USB device in order to be able to communicate the ESP8266 device with a terminal.

![wiring ESP8266-1](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/ESP8266_1-Wiring.jpg)

1. Connect the RxD pin on the ESP8266-01 to the TxD on the USB to serial device.
2. Connect the TxD pin on the ESP8266-01 to the RxD on the USB to serial device.
3. Connect the ground pin on the ESP8266-01 to ground on the USB serial device. This can be done directly or through a common ground.
4. Connect the VCC pin on the ESP8266-01 to the VCC (votage out or Voltage +) on the USB to serial device. this can be done directly or via a common power line. Ensure that the voltage is 3.3 volts!
5. Connect the CH_PD pin on the ESP8266-01 to VCC or any 3.3v power source.
6. Ensure that GPIO0 on the ESP8266 is **not** set low via a ground.

_Refer to the table below for a summary_   

| ESP8266_01 | Direct/breadboard | serial - USB | Explanation                                        |
|------------|-------------------|--------------|----------------------------------------------------|
| RxD        | Direct            | TxD          | Enable communications to receive and transmit data |
| TxD        | Direct            | RxD          | Enable communications to receive and transmit data |
| GND        | via breadboard    | GND          | Common ground zero voltage reference for all pins  |
| VCC        | via breadboard    | VCC          | Power supply                                       |
| CH_PD      | via breadboard    | VCC 3.3V     | To enable the chip                                 |

**Note: In order to communicate with the ESP8266, the GPIO0 pin IS NOT TO BE set low (by connecting to GND) unless wanting to enter flash mode.**

**Testing the Connection**

1.Connect the USB cable to the serial to USB device and the computer.  
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esp8266%20is%20connected%20to%20pc.jpg)  

2.Open the ESPlorer that is provided (via the installer). Make sure the USB cable is connected to the computer so the ESPlorer can detect which COM port is available. **This should be the same as the one you noted previously in step 6 installing driver.**   

3.Click on the ‘open’ button to open the port and start communicating with the device. The ‘Open’ ‘DTR’ ‘RTS’ circles should display green if in the correct mode. The output may come out as ERROR if the NodeMCU or MicroPython firmware is not yet flashed.  
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esplorer%20greenlights%20and%20error%20firmware.png)
if NodeMCU firmware **is** detected, please do step 4. Otherwise, please do step 5. 

4.(NODEMCU FIRMWARE DETECTED) Depending on which firmware is detected, do the following  
    - Issue the command node.heap(). Do this by typing it in, then clicking send to ESP.  
    - a response will come with the heap size. The port can now be closed by clicking the ‘close’ button, and the USB cable can be disconnected from the computer.  
   
5.(NODEMCU FIRMWARE NOT DETECTED)Click on the ‘AT v0.20’ tab on the left panel to enter AT commands.    
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esploer%20circle%20at%20tab.png) 
AT command can be issued to the ESP8266 by clicking the ‘AT’ button on the left hand side on the panel. This is just a hello message, and if the ESP8266 is in the correct mode the output should return with an ‘OK’ message. The port can now be closed by clicking the ‘close’ button, and the USB cable can be disconnected from the computer.
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esplorer%20testing%20at.png)  

###Outcomes:
You should now be able to
* Install FTDI drivers.
* Achieve communication with ESP8266-01 via a PC.
* Test if the connection of the wiring is done successfully.

## ESP8266-012
###Technologies, Tools, and Resources used:
* A Computer.
* Cables.
* A 3.3V capable Serial-USB adapter.
* Micro USB to USB cable.
* ESPlorer IDE.
* ESP8266-012 full evaluation board.

### ESP8266-012 Connectivity Guide  
**Installing drivers for serial to usb adapter**  
Please refer to the esp8266-01 section for guidance on driver installation.  

**Connection wiring between the ESP8266-012 and a serial to USB device**   
This section shows how to wire up the ESP8266-012 to USB device in order to be able to communicate the ESP8266 device with a terminal.

![wiring of ESP8266-12](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/wiringToPc/esp8266%20wiring%20guide.png)

1. Connect the RxD pin on the ESP8266-12 to the RxD pin on the USB serial device.
2. Connect the TxD pin on the ESP8266-12 to the TxD pin on the USB serial device.
3. Connect the ground pin on the ESP8266-01 to a ground. This can be done directly by connecting to ground on the usb to serial device, or through a common ground which both connect too.
4. Connect the VCC pin on the ESO8266-12 to the VCC on the usb serial device, ensuring that the voltage is 3.3v.
5. Ensure the jumper pin between gpio0 and ground is not inserted. This is the two pins just below the ground pin.
![jumper](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/jumper.jpg)   
_Image of a jumper_

_Refer to the table below for a summary_   

| ESP8266 12 Full Eval. Board | serial-USB | Explanation                                        |
|-----------------------------|------------|----------------------------------------------------|
| TxD                         | TxD        | Enable communications to receive and transmit data |
| RxD                         | RxD        | Enable communications to receive and transmit data |
| GND                         | GND        | Common ground zero voltage reference for all pins  |
| VCC                         | VCC 3.3V   | Power supply (optional if using batteries)         | 

_Note RxD to RxD and TxD to TxD!! this is due to mislabeling on the evaluation board._

**Testing the Connection**  
Refer to the same section in the esp8266-01 guidance section.
