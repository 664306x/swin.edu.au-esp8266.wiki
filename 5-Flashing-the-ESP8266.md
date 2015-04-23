##Wiring the chip to the USB-Serial cable

##Flashing using pyserial (Windows/Linux)

##Flashing using the NodeMCU Windows GUI 
In this section, a method for flashing the ESP8266 default AT firmware with NodeMCU firmware is given. NodeMCU is a LUA programming language based interpreter that runs directly on ESP8266. It is a flexible language, event-driven advanced API for hardware IO and network applications.
The NodeMCU flasher is a firmware programmer for NodeMCU DEVKIT v0.9 and is available for both 32-bit and 64-bit windows.

The following are the additional tools that will be needed:
- NodeMCU Flasher (availible from the installer or at https://github.com/nodemcu/nodemcu-flasher)  
- NodeMCU firmware (availible form the installer or at https://github.com/nodemcu/nodemcu-firmware)  
- 1 x Jumper (if using esp8266_12 full evaluation board)  
![jumper](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/jumper.jpg)  
- 1 x Female to female DuPoint jumper cable (if using other esp8266)  
![fem fem dupont](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/female%20female%20dupont.jpg)  
Note: To enter flash mode in the ESP8266 MUST set GPIO0 to low before powering up. This is done by connecting the pins on GPIO0 and GND together using the jumper as shown below.  
![esp826612FigFlashPins](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/esp8266%20full%20eval%20pins%20(grn%20and%20gpio0%20highlighted).png)
![esp826612photoflashpins](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/esp8266%20picture%20jumper%20highlighted.jpg)  
1.Power up the ESP8266 with GPIO0 connected to GND, a red light can be seen to indicate it is in flash mode.  
![esp8266_inflashmode](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/esp8266%2012%20led%20light%20flash%20mode.jpg)  
2.Start the NodeMCU Flasher that is provided. The COM Port should automatically detect which port is corresponding to the USB adapter when it is connected to the computer.  
![nodemcuFlashSofwareIdentifyCom](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/nodemcu%20windows%20flasher%20com%20port%20identified.png)  
3.Click on the ‘Config’ tab menu to set the firmware path to be flash onto the ESP8266. Make sure it is INTERNAL://NODEMCU with binary 0x00000.  
![nodemcuFlashSoftwareConfigTab](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/nodemcu%20windows%20flasher%20config%20tab.png)  
4.Go back to the operation tab. Click on the ‘Flash(F)’ button to start the flashing process. The progress bar will start to increase and the MAC address for the ESP8266 Access Point(AP) and Station(STA) will be showed. The lights of the ESP8266 will flash multiple times during this process.  
![nodemcuFlasherInProgress](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/nodemcu%20windows%20flasher%20flashing%20progress.png)  
5.When successfully flash, a green checkmark will appear at the bottom left corner. The jumper on the GPIO0 and GND can now be remove.  
![nodemcuFlasherComplete](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/nodemcu%20windows%20flasher%20flashing%20complete.png)  

