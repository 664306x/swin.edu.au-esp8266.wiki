## ESP8266 chip
The ESP8266-12 is mounted to a Printed Circuit Board (PCB), with all the GPIO pins brought out to nice friendly 2.54mm-pitch header pins. The board comes attached with a 3 x AA cells which runs though an on-board regulator and ensures a neat 3.3V, alternatively you can provide 3.3V directly to the VCC pin to power the ESP8266.
![ESP8266-12 layout](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Layout%20of%20ESP8266-12.jpg)   
_Layout of the ESP8266 – 12 Full Evaluation Board_  

The ESP8266-1 is.
![ESP8266-1 layout](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Layout%20of%20ESP8266-1.jpg)   
_Layout of the ESP8266 – 1_

- Comparison of models covered (pinned ESP-01, ESP-12 full evaluation board- features and advantages/disadvantages)
- Layout and wiring diagrams of each board
- Key technologies used with the chip:
    
## Pins on the ESP8266
GPIO - General Purpose Input/Output: 
* These programmable pins are used to control actuators and to read sensors. 
* There is 2 GPIOS on the ESP-01 and 10 GPIOS on the ESP-12, 1 of the GPIO on the ESP-12 has an analogue to digital converter and can read a range of voltages, this is used to read analogue devices

VCC:
- Stands for Voltage at the common collector, or simply power in.
- ESP8266 runs on 3.3v
- ESP8266 CANNOT take 5v

GND
- Ground, Negative line or power out

PWM
- Pulse width modulation
- Creates a square wave though turning on and off a digital output
Emulates an analogue signal
http://i.stack.imgur.com/LykY8.png

RX and TX: Receive and Transmit respectively, this is how though the USB-Serial adapter the computer can program the ESP8266

TTL
- Transistor - transistor logic
- Used as a USB to serial adaptor
- Used to program the ESP8266
- Interfaces with the RX and TX pins 


##Bread Board/Prototype Board:
Used to easily test circuitry before committing to soldering joints and components together, as well as looking for circuit problems.
Left is a picture of a Breadboard and on the right is the inner tracing of the breadboard
The long red and blue lines are one continues track and thus any pin within those traces will be connected, these lines are typical used for power and ground respectively
In the middle the tracks connect sidewise in lines of 5 and are used to connect smaller components together
The gap in the middle is used for certain components design to give all of its pins to different tracks and have no short circuiting. The ESP-01 is not designed for this gap

![](http://cdn.instructables.com/F4P/UCSC/GT8EUHQ9/F4PUCSCGT8EUHQ9.LARGE.jpg)
![](http://ecee.colorado.edu/~mathys/ecen2250/myDAQ01/breadboard_90.png)


- How a breadboard works
- Example photo of a breadboard
- Inner layout of a breadboard

## Cabling required (jumper cables - m-m, m-f, f-f)

## USB-Serial converters

USB to Serial converters will plug into a USB port on your PC, and provide input and output to a serial device, and connections to power and ground using a set of pins (or pin plugs) on the other side. Like all PC devices, they need drivers to work, and these are typically provided online by the manufacturer for Windows and OSX. For major distributions of Linux such as Ubuntu or Fedora with a recent kernel, they are typically already installed.

We will provide examples of the 3 common chipsets available below. Feel free to use any USB-Serial device that you can find, but you MUST make sure that the device has a setting for 3.3 V (3.3 Volts), rather than just the 5V setting you might otherwise find. If you use 5 Volts on the ESP8266 (including on the serial connection pins), you will fry it and it will become permanently unusable, which will surely make you a sad panda.

## Power sources

##Voltage Regulator
Used to lower voltages down to 3.3v for the ESP8266, remember that the higher the voltage the more heat the regulator will create and if it gets to hot it may break.

## Sensors used in the guide 

## LED