## Breadboard setup

## Code to blink LED

To choose which LED to blink, the corresponding IO index to the GPIO pins need to be known. Below are the corresponding IO index to the GPIO pins. In this guide, the GPIO12, GPIO13 and GPIO15 will be used to turn on and off the LED. Each of this GPIO pins controls different colour GPIO12 – GREEN, GPIO13 – BLUE and GPIO15 – RED.

| IO index | ESP8266 pin | IO index | ESP8266 pin  |
|----------|-------------|----------|--------------|
|  0 [*]   |    GPIO16	 |    7	    |  GPIO13      |
|    1     |    GPIO5	 |    8	    |  GPIO15      |
|    2     |    GPIO4	 |    9	    |  GPIO3       |
|    3     |    GPIO0	 |    10    |  GPIO1       |
|    4     |    GPIO2	 |    11    |  GPIO9       |
|    5     |    GPIO14	 |    12    |  GPIO10      |
|    6     |    GPIO12	 |          |              |

1. Start by opening the ESPlorer with the ESP8266 connected to the computer and click on the ‘open’ port button.
![esplorer open port](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/esplorer%20open%20port.png)

2. To turn on/off the green LED of the ESP8266, the GPIO12 need to be set high to turn on and low to turn off. The corresponding IO index to the GPIO12 is pin 6 from the table.   
Note: By default the green LED should be on so in this test we will turn it off.   
The code is as follow:   
`gpio.mode(6, gpio.OUTPUT) -- set pin index 6 to GPIO output mode`   
`gpio.write(6, gpio.LOW) -- set GPIO12 to low`

Copy the codes and paste it on ESPlorer left panel.

## Code to blink LED through webserver 