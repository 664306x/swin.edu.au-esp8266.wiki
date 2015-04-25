## Breadboard setup

## Code to blink LED

The objective of this section is to control the GPIO pins on the ESP8266, learn how to code using LUA on how to achieve it and be more familiarize on how to use the ESPlorer IDE. At this stage you should be able to know how to test the connectivity of the ESP8266 and send messages to the ESP8266 and getting a respond.

To start off, we want to know which LED to choose to blink. The corresponding IO index to the GPIO pins need to be known. Below are the corresponding IO index to the GPIO pins. In this guide, the GPIO12, GPIO13 and GPIO15 will be used to turn on and off the LED. Each of this GPIO pins controls different colour GPIO12 – GREEN, GPIO13 – BLUE and GPIO15 – RED.

| IO index | ESP8266 pin | IO index | ESP8266 pin  |
|----------|-------------|----------|--------------|
|  0 [*]   |    GPIO16	 |    7	    |  GPIO13      |
|    1     |    GPIO5	 |    8	    |  GPIO15      |
|    2     |    GPIO4	 |    9	    |  GPIO3       |
|    3     |    GPIO0	 |    10    |  GPIO1       |
|    4     |    GPIO2	 |    11    |  GPIO9       |
|    5     |    GPIO14	 |    12    |  GPIO10      |
|    6     |    GPIO12	 |          |              |

1.Start by opening the ESPlorer with the ESP8266 connected to the computer and click on the ‘open’ port button.
![open port](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/esplorer%20open%20port.png)

2.To turn on/off the green LED of the ESP8266, the GPIO12 need to be set high to turn on and low to turn off. The corresponding IO index to the GPIO12 is pin 6 from the table.   
**Note:** By default the green LED should be on so in this test we will turn it off.
The code is as follow:

	gpio.mode(6, gpio.OUTPUT) -- set pin index 6 to GPIO output mode
	gpio.write(6, gpio.LOW) -- set GPIO12 to low

Copy the codes and paste it on ESPlorer left panel.
![on LED](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/on%20LED.png)

3.Send the commands to the ESP8266 by clicking the ‘Send to ESP’ button. The green LED as observe will be turn off.
![off LED](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/off%20LED.png)


4.In order to turn it back on, change the code to ‘gpio.HIGH’.

     gpio.mode(6, gpio.OUTPUT) -- set pin index 6 to GPIO mode   
     gpio.write(6, gpio.HIGH) -- set GPIO12 to high
![set high](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/set%20on%20LED.png)

5.To turn on the blue LED, change the number to 7 to set the GPIO13. Replace with the code above with these one.   
**Note:** The blue LED at start-up is on but with a very faint light. So when setting it high the colour of the LED will have a combination of colour. The GPIO can be play around to get different LED colour.

	gpio.mode(7, gpio.OUTPUT) -- set pin index 7 to GPIO mode
	gpio.mode(7, gpio.OUTPUT) -- set pin index 7 to GPIO mode   
	gpio.write(7, gpio.HIGH) -- set GPIO13 to high

or number 8 for red LED

	gpio.mode(8, gpio.OUTPUT) -- set pin index 8 to GPIO mode
	gpio.write(8, gpio.HIGH) -- set GPIO15 to high
![different LED](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/different%20LED.png)

6.Instead of having to change the code to set it high or low every time. A better way is to use if else statement like this. Copy the following code and paste into ESPlorer then send it to the ESP8266. This code set the GPIO pin to high if it is low and vice versa. The pin number can be change as well if want other GPIO to be set.

	pin = 6 -- assign 6 into variable pin   
	gpio.mode(pin, gpio.OUTPUT) -- set pin index 6 to GPIO mode   
	led_state = gpio.read(pin) -- read GPIO12 state (0,1) and assign it into led_state   
	if led_state == gpio.LOW then -- if led_state is equal to low (0)   
	led_state = gpio.HIGH -- assign led_state to gpio.high   
	gpio.write(pin, led_state) -- set GPIO12 to high   
	else   
	led_state = gpio.LOW -- assign led_state to gpio.low   
	gpio.write(pin, led_state) -- set GPIO12 to low   
	end -- end of statement

7.To turn on and off the LED repeatedly the timer alarm is used. Start by clicking the open folder at the left and choosing the file ‘led_blink_lua.lua’ that is provided at the example folder.
![import file](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/import%20file.png)

8.Open the file and the codes will be loaded to the ESPlorer. Send to ESP and observe the blinking.
![imported file](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/imported%20file.png)

9.The parameter of the timer is tmr.alarm(id, interval, repeat, function do()). To stop the timer alarm, use this command where 1 is the alarm id.

	tmr.stop(1) -- stop timer alarm id 1

10.To save the coding being done, ESPlorer can help save the file onto the ESP8266 flash memory so that it can be run for future purposes. This is done by clicking on the ‘Save to ESP’ button. The output is as shown if it is done successfully.
![save to esp](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/save%20to%20esp.png)

###Outcome:
* Able to code simple LUA scrpit to control the GPIO pins to turn the LED on/off
* Able to load samples code into the ESPlorer IDE and save working codes
* Able to identify corresponding IO index to GPIO pins

## Code to blink LED through webserver 