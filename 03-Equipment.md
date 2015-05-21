## ESP8266 chip
The ESP8266-12 is mounted to a Printed Circuit Board (PCB), with all the GPIO pins brought out to nice friendly 2.54mm-pitch header pins. The board comes attached with a 3 x AA cells which runs though an on-board regulator and ensures a neat 3.3V, alternatively you can provide 3.3V directly to the VCC pin to power the ESP8266 (Tronixlabs 2015).
![ESP8266-12 layout](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Layout%20of%20ESP8266-12.jpg)   
_Layout of the ESP8266 – 12 Full Evaluation Board_  

The ESP8266-1 chip and layout is shown below.
![ESP8266-1 layout](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Layout%20of%20ESP8266-1.jpg)   
(Seeedstudio.com 2015 & 1.bp.blogspot.com 2015)   
_Layout of the ESP8266 – 1_

![Pin layout of the ESP-01](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/esp-01_pins.jpg)
_The pin layout of the ESP-01 as seen from the bottom_

ESP8266-01 and ESP8266-12 boards are vastly different despite having the same chip.

ESP8266-01 is much simpler and only provides the user with 2 GPIOs (GPIO 0 and GPIO 2), the reset pin and the serial connections (RX and TX)

ESP8266-12 provides a lot more to the user over the ESP8266-01, along with everything from the ESP8266-01 the ESP-12 also has 7 more GPIOS (4,5,12,13,14,15 and 16), the special GPIO with an Analogue to digital converter (pin labeled ADC), ADC pin also has a light dependent resistor for testing, GPIOs 0,2,4,5,14 and 16 have there own little red LED and GPIO 12,13 and 15 are attached to a RGB LED with 12 being green, 13 being blue and 15 being red. 
    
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
- Can be used in such applications as dimming lights or playing sounds
- Voltage is contorted by the duty cycle, if the voltage is applied for half the time you will get 50% duty cycle as seen in the accompanying picture
- Frequency is how often the duty cycle is output
- If connected to an LED, a Duty cycle of 50% will half the amount of light produced by the LED, Just as if the duty cycle is 10% it will dim the LED to 1/10th of it normal brightness
![PWM Explained](http://i.imgur.com/g6XamnG.jpg)

RX and TX 
- Receive and Transmit respectively, this is how though the USB-Serial adapter the computer can program the ESP8266

TTL
- Transistor to transistor logic
- Used as a USB to serial adaptor
- Used to program the ESP8266
- Interfaces with the RX and TX pins 


##Bread Board/Prototype Board:
Used to easily test circuitry before committing to soldering joints and components together, as well as looking for circuit problems.
below you will find a picture of a Breadboard, a picture of a breadboards inner tracing and a drawing of how the traces are connected.

The long red and blue lines are one continues track and thus any pin within those columns will be connected, these lines are typical used for power and ground respectively
In the middle the tracks connect sidewise in lines of 5 and are used to connect smaller components together
The gap in the middle is used for certain components design to give all of its pins to different rows and have no short circuiting. The ESP-01 is not designed for this gap

![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Breadboard%2001.jpg)   
(Cdn.instructables.com 2015)   
![](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/breadboard_2%20Layout.png)   
(Ecee.colorado.edu 2015)
![Breadboard with the backing removed](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/learn_arduino_breadboard_back_in_bits.jpg)

##Bread Board Quick Lesson:
Try connecting an LED:

1. Connect the negative side of the LED (The shorter of the two legs or the flattened side of the bulb of the LED) to any row within the center area (Typical numbered), then connect the positive side (The longer of the two legs) to a different row. (I.E negative side to row 1 and Positive to Row 3 ) **Remember where you put the Negative and Positive legs as this will be important later**

2. Using a power source(Battery pack or otherwise) plug the positive (typically red) into the red power column on the side (The one right where the red line is), now plug the Negative line (typically black) into the blue power column also on the side (The one right where the blue line is). make sure that the positive and the negative line aren't in the same column.
![](http://i.imgur.com/py1uaSa.jpg?1)
3. Now using a jumper cable connect the red power column to the same row as the positive pin of the LED (Go back to step one and remember which way you plugged it in)
4. Finally connect with a jumper the blue power column to the same row as the negative pin of the LED (Go back to step one and remember which way you plugged it in)

**The LED should be lit, if you have any problems make sure the LED's legs are in different rows and the power packs cables are in different columns. Check the accompanying picture for an example**

![](http://i.imgur.com/qGCJCN1.jpg?1)

 

## Jumper Cables

Jumper cables have pins that conveniently plug into the holes in a breadboard. They come in 3 types, based on whether the ends have pins (Male-Male) or pin plugs (Female-Female), or one of each (Male-Female). To make circuits on a breadboard, you are definitely going to need some Male-Male jumper cables, and Female-Male for connecting pins on the ESP8266 to the breadboard. You will also need either or both of Female-Male and Female-Female cables to connect your ESP8266 to the serial pins (or pin plugs) on your device. You can also use a Female-Female jumper cable in place of the jumper if your ESP-12 came without one, or on your USB-serial adapter if your device uses one to switch the voltage (see the next section). And of course, plugging a female and male end together can be used to make a longer cable of a different type, if you are short of one or the other.

![Jumper cables](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/cables-pic.jpg)
 
## USB-serial adapters

USB to serial adapters will plug into a USB port on your PC, and provide input and output to a serial device, and connections to power and ground using a set of pins (or pin plugs) on the other side. Connection from the device to the USB port on your computer is generally through a USB-micro USB cable, which is the same cable you will find for connecting and charging practically every recent Android phone (see a picture of a cable sold by [Adafruit](http://www.adafruit.com/products/2379) below). This USB-micro USB cable may or not be included with the adapter. Like all PC devices, the adapter will need a driver to work, and these are typically provided online by the manufacturer for Windows and Apple computers. For major distributions of Linux such as Ubuntu or Fedora with a recent kernel, they are probably already installed.

![USB to Micro USB cable from Adafruit](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/2379-00.jpg)

We will provide examples of devices that use the 3 common chips currently available. Feel free to use any USB-serial adapter that you can find, but you MUST make sure that the device has a setting for 3.3 V (3.3 Volts), rather than just the 5V setting you might otherwise find. If you use 5 Volts on the ESP8266 (including on the serial connection pins), you will fry it and it will become permanently unusable, which will surely make you a sad panda.

![USB-serial adapter from Freetronics](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/USBSERIAL-oblique_1024x1024.jpg)

This is a USB-Serial adapter from an Australian company called [Freetronics](http://www.freetronics.com.au/collections/modules/products/usb-serial-adapter), which uses the ATmega16u2 MCU chip. It is dearer than the other adapters we looked at, but also functions as a full breakout board for this chip, which you may like if you pursue more electronics projects later. It also comes with the cable included. This device can be switched between 3.3V and 5V using the marked switch on the front. It also has female connectors (pin plugs) for the cables, so you will need 2 male-male cables for powering the breadboard, and 2 male-female cables for attaching to the serial pins of the ESP8266.

![FTDI-based USB-serial adapter from TInysine](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/FTDI%20BASIC-MICOR-6.jpg)   
(Tinyosshop.com 2015)

This is an example of an FTDI-based adapter. This particular device is from a manufacturer called [Tinysine](http://www.tinyosshop.com/index.php?route=product/product&product_id=600), but there are innumerable other adapters based on this chip. Switching between 3.3V and 5V on this device is done by moving the jumper onto the pin nearest the desired voltage marking (the middle pin is always connected). This device also features female connections for connecting the jumper cables.

![A PL2303-HX based USB to serial adapter](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/P1000981.JPG)

This adapter uses a PL-2303HX chip, and was purchased cheaply on Ebay. It features pins to attach female ends of a jumper cable to. It doesn't have a switch for moving between 3.3V and 5V - instead it has 2 pins for each voltage. Such a configuration might be useful if you want to use sensors for your project that require 5 Volts - you can run the sensor using the 5V out and the ESP8266 using the 3.3V out at the same time. However, this won't be necessary for any of the example projects in this guide.

## Power sources

The ESP8266 requires between 3 and 3.6 Volts to work. When you're building, programming and debugging your projects you can power them using the voltage supplied by the USB-Serial adapter. If you want to have your ESP8266 running without being connected to your PC though, you will need a power source such as a battery pack. If you're using the ESP-12 development board, you already have a battery pack for 3 AAA batteries attached. For the ESP-01, you can buy a battery pack that supplies at least 3 Volts. If the battery pack supplies over 3.6 volts, you will also need a voltage regulator (see below).

##Voltage Regulator

Used to lower voltages, in this case we need to lower the voltage to 3.3v for the ESP8266. Remember that a voltage regulator can only take so much voltage above its output and will create a lot of heat, the more heat the voltage regulator endures will shorten its lifespan.

## Sensors used in the guide 

## LEDs

An LED is a Light Emitting Diode. They are useful for indicating visually when a current is flowing. We will be using an LED in the first project of the guide.

LEDs, like all electronic components, have a range of voltage tolerance. This is usually somewhere around 2 Volts for an LED, so you will need a resistor (see below) to lower the voltage to a level it can tolerate. Not using a resistor will cause the LED to burn out after a short period of use. The voltage tolerance for the LED should be stated by the seller.

LEDs must be connected in a circuit the right way. If you connect an LED the wrong way, it won't light up and may burn out.

## Resistors

Resistors exist simply to reduce voltage and/or current in a circuit. Resistance, voltage and current are all linearly related (a relationship known as Ohm's Law), so increasing resistance will cause a corresponding decrease in the other two. Resistors can be connected in any direction.

Resistors are marked with a standardized series of colored bands that state their level of resistance.