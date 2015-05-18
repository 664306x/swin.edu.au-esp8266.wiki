###Technologies, Tools, and Resources used:
* An ESP-01 or the ESP8266-12 Full evaluation board, flashed with NodeMCU
* A PC or laptop to program the device with
* A 3.3V capable Serial-USB adapter
* Jumper cables
* A breadboard
* An LED
* A wireless network to connect to

###Objectives:   

* Use Lua scripting to control the GPIO pins on the ESP8266
* Learn to identify corresponding IO index to GPIO pins using the table index
* Learn to use ESPlorer IDE to make a serial connection, load scripts to the device and run them.

At this stage you should be comfortable with making a serial connection (Section 5 - Communicating with the device) and have flashed the device with the latest edition of the NodeMCU firmware (Section 6 - Flashing the device).

This project will cover the 'Hello World!' of hardware, getting a light to turn on and off. We will turn an LED attached to a breadboard on and off using GPIO0. This means you will be able to use either the ESP-01 or the ESP-12 board for this project. To get into the spirit of Internet of Things applications, we will then extend this to a web page with a form, through which you or anyone on the local network will be able to turn the LED off or on. We will also present an optional section at the end for readers with the ESP-12 board, to use the multi-colour LED built into the board instead of the breadboard.

## Breadboard setup

A picture of the breadboard setup is presented below. We have the voltage and ground connections from the power source - at this stage, the connected USB-Serial adapter set to 3.3V - delivering power to the circuit. An additional voltage and ground wire are attached via the breadboard rails to power the ESP8266. There is an additional voltage wire going to CH_PD (this is only required for the ESP-01, as the ESP-12 evaluation board has this connection built in). There is then a lead from the GPIO0 pin on the ESP8266 connecting to the resistor and LED in series, which then loops back to ground to complete the circuit.

<figure class="img-caption" itemscope itemtype="http://schema.org/ImageObject">
  <img src="https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/helloworld_esp1.JPG" alt="Picture of the breadboard setup" itemprop="contentURL">
  <figcaption itemprop="description">
    The setup of the breadboard, pictured here with an ESP-01. Voltage to the board is being supplied by the USB-Serial adapter (the red wire connected to VCC, and the black wire connected to GND). The green wire connects Rx on the adapter to Tx on the ESP-01, and the white wire connects Tx on the adapter to Rx. The other red and black wires are connecting voltage and ground to the ESP-01, and the yellow wire connnects CH_PD to voltage (only needed if you are using the ESP-01, the ESP-12 is manufactured with this connection). The grey wire connects GPIO0 to the positive side of the LED, and the resistor connects the negative side to ground. The blue cable is attached to the Reset (RST) pin on the ESP8266; you can quickly insert and remove the pin on the ground rail of the breadboard to perform a hardware reset of the device.
  </figcaption>
</figure>


![Picture of the breadboard setup](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/helloworld_esp1.JPG)

## Instructions

To start off, we want to know which index to use. NodeMCU needs the corresponding IO index to the GPIO pin. These are presented below. This index is used as the argument to the NodeMCU function for reading a GPIO pin, gpio.read(index).

| IO index | ESP8266 pin | IO index | ESP8266 pin  |
|----------|-------------|----------|--------------|
|  0 [*]   |    GPIO16	 |    7	    |  GPIO13      |
|    1     |    GPIO5	 |    8	    |  GPIO15      |
|    2     |    GPIO4	 |    9	    |  GPIO3       |
|    3     |    GPIO0	 |    10    |  GPIO1       |
|    4     |    GPIO2	 |    11    |  GPIO9       |
|    5     |    GPIO14	 |    12    |  GPIO10      |
|    6     |    GPIO12	 |          |              |

*0 (GPIO16) can only be used as gpio read/write. no interrupt supported. no pwm/i2c/ow supported.
This my become a problem in your own personal projects however it will not interfere with this guide


1.Start by opening the ESPlorer with the ESP8266 connected to the computer and click on the ‘open’ port button.  
**Note:** If there is no COM port in the text box above you may need to click the refresh button on the right hand side of the open button. Also Make sure the COM port is the same as you discovered in Section 5 (Communicating with the ESP8266: wiring up the device for a serial connection, Step 6)  

2.To turn on/off the LED on the breadboard, the GPIO0 needs to be set to output mode, and then set to high to turn on and low to turn off. The corresponding IO index to the GPIO0 is pin 3 from the table.  
The code is as follows:    
**Note:** for the ESP8266_12 besides the GPIO12,13,15 the rest of the GPIO pins works oppositely. The LED will turn on when set low and off when set high.

```lua
gpio.mode(3, gpio.OUTPUT, gpio.PULLUP) -- set GPIO0 to output mode
gpio.write(3, gpio.HIGH) -- set GPIO0 to high               
```    

Try this code out by copying and pasting it to one of the snippets in ESPlorer.

3.Send the commands to the ESP8266 by clicking the ‘Send to ESP’ button. The LED will turn on.

![Example Picture of running a script](http://i.imgur.com/YHEKsXc.jpg)

4.In order to turn it back off, change the code to ‘gpio.LOW’.
```lua
gpio.write(3, gpio.LOW) -- set GPIO0 to low              
```

To read the state of the pin use this command. 0 is set low, 1 is set high.
```lua
print(gpio.read(3))
```

5.To adjust the brightness of the LED, the PWM (Pulse Width Modulation, Read more about this in Section 3 Equipment) command is issued: pwm.setup(pin, clock, duty) where pin is the index 1-12, clock is the PWM frequency 1-1000 (the lower the clock the slower the LED flicker the higher the clock the faster the LED flicker) and duty is the duty cycle 0-1023 (the lower the duty cycle the lower the brightness the higher it is the brighter it gets)   

```lua
pwm.setup(3, 100, 512) -- set pin index 3 as PWM output, frequency is 100Hz, duty cycle is half.
pwm.start(3) -- start PWM          
```

To stop the pwm and quit the PWM mode, issue the following commands:

```lua
pwm.stop(3) -- stop PWM for pin index 3
pwm.close(3) -- quit PWM for pin index 3        
```

6.To turn on and off the LED repeatedly the timer alarm is used. Try sending the following code snippet:

```lua
 -- Blink an LED light attached to GPIO0 on and off repeatedly
    gpio.mode(3, gpio.OUTPUT, gpio.PULLUP)

    function blinky()
        if gpio.read(3) == 1 then
            gpio.write(3, gpio.LOW)
        else
            gpio.write(3, gpio.HIGH)
        end
    end
    
    tmr.alarm(0, 500, 1, blinky)
```
   
7.The parameter of the timer is tmr.alarm(id, interval, repeat, function do()). To stop the timer alarm, use this command where 1 is the alarm id.
```lua
tmr.stop(0) -- stop timer alarm id 0
```

## Controlling the LED through a simple web server

###The objective:   

* Connect the ESP8266 to an access point
* Setup the ESP8266 to become its own access point
* Create and host webserver on the ESP8266 that allow device to connect to it through TCP/IP
* Control the GPIO pin on ESP8266 from the webserver
* Run program once ESP8266 boot up

It's time to get connected.

1.There are 3 Wi-Fi mode that can be set on the ESP8266, wifi.STATION, wifi.SOFTAP, and wifi.STATIONAP. In this section we are going to cover on all 3 modes.   

* wifi.STATION acts as a wireless client and is used to connect to a wireless Access Point (AP).
* wifi.SOFTAP acts as an Access Point - the ESP8266 will broadcast an SSID, and other wireless devices will be able to connect to it.
* wifi.STATIONAP is when the ESP8266 functions in both of the previous modes at once, acting as both a wireless access point and as a client on an existing network.

**The following examples show how to set the mode for the ESP8266:**  
**Note:** Replace the ‘SSID’ and ‘password’ to your own access point network connection.

Set STATION mode:
```lua
wifi.setmode(wifi.STATION) -- connect as a wireless client
wifi.sta.config("SSID","password") -- set credentials to connect to the existing network
```

Set SOFTAP mode:   
```lua
wifi.setmode(wifi.SOFTAP) -- set mode as access point
wifi.ap.config({ssid= "ESP_TEST", pwd="123456789"}) -- configure own SSID as ‘ESP_TEST’ and password as ‘123456789’
```

Set STATIONAP mode:   
```lua
wifi.setmode(wifi. STATIONAP) -- set mode to station access point
wifi.sta.config("SSID","password") -- configure network credential to connect to access point network
wifi.ap.config({ssid= "ESP_TEST", pwd="123456789"}) -- configure own SSID as ‘ESP_TEST’ and password of ‘123456789’
```

To determine what mode you are in, mode 1 - STATION, mode 2 - SOFTAP, mode 3 - STATIONAP.  
Use this command:
```lua
print(wifi.getmode())
```
2.To check if the ESP8266 is connected to the access point. The ip address, subnet mask, and gateway ip address will be shown using the following command. Some useful commands can also be found at the ESPlorer right panel at the bottom.
   
If in STATION mode:
```lua
print(wifi.sta.getip()) -- show the IP address that has been assigned to the device
```

If in SOFTAP mode:
```lua
print(wifi.ap.getip()) -- show the IP address that has been assigned to the device
```

3.Once verified that the IP address is assigned to the ESP8266. A simple http webserver can be created on the ESP8266 and host to any device connected to it.



**Try out the following code, just copy it to the ESPlorer:**
```lua
srv=net.createServer(net.TCP)
srv:listen(80,function(conn)
    conn:on("receive",function(conn,payload)
        print(payload)
       	conn:send("<h1> Hello, NodeMcu.</h1>")
    end)
	conn:on("sent",function(conn) conn:close() end)
end)
```

4.To test if the webserver is working, open a web browser and type the ip address of the ESP8266 assigned to it on the URL. Go to step 2 to verify the ip address. If using the SOFTAP mode, make sure the device you want to check the webserver is connected to the ESP8266 broadcast SSID.

5.From the ESPlorer IDE it can be seen that the device is accessing the webserver that has been created on the ESP8266.

6.To control the GPIO pin through the webserver on the ESP8266 use the following code. The option list is added to the webserver allowing the option to set the GPIO pin high or low.      
**Try this code out and remember to replace the ‘SSID’ and ‘password’ to your own access point network connection.**

```lua
-- Simple web server for the ESP8266, for turning an LED on and off
-- Author: Edward Francis Gilbert  Date: Sunday 10 May 2015

function checkWiFiStatus()
  local s = wifi.sta.status()
  print("WiFi Status: " .. s) 
  if s == 5 then
    tmr.stop(0)
    print("Connected on " .. wifi.sta.getip())
  end
end

wifi.setmode(wifi.STATION)
wifi.sta.config("ssid", "password")
print('Attempting connection')
wifi.sta.connect()
tmr.alarm(0, 1000, 1, checkWifiStatus)

gpio.mode(3, gpio.OUTPUT)
-- Let's start off with the light off
gpio.write(3, gpio.LOW)

srv=net.createServer(net.TCP, 3)
    print("Server created on " .. wifi.sta.getip())
srv:listen(80,function(conn)
    conn:on("receive",function(conn,request)
    print(request)
    _, j = string.find(request, 'led_light_switch=')
    if j ~= nil then
        command = string.sub(request, j + 1)
            if command == 'on' then
                gpio.write(3, gpio.HIGH)
            else
                gpio.write(3, gpio.LOW)
            end
    end
    conn:send('<!DOCTYPE html>')
    conn:send('<html lang="en">')
    conn:send('<head><meta charset="utf-8" />')
    conn:send('<title>Hello, World!</title></head>')
    conn:send('<body><h1>Hello, World!</h1>')
    -- Send the current status of the LED
    if gpio.read(3) == gpio.HIGH then
        led = "ON"
    else
        led = "OFF"
    end
    conn:send('<p>The light is ' .. led .. '</p>')
    conn:send('<form method="post">')
    conn:send('<input type="radio" name="led_light_switch" value="on">ON</input><br />')
    conn:send('<input type="radio" name="led_light_switch" value="off">OFF</input><br />')
    conn:send('<input type="submit" value="Light Switch" />')
    conn:send('</form></body></html>')
    end)
end)
```

7.Test it in the same way at step 4. Open the web browser and use the ESP8266 ip address at the URL to access the webserver. This time the option of setting the GPIO pin on/off can be seen.
![web toggle](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/web%20toggle.jpg)

8.The program code for the ESP8266 on ESPlorer IDE can be saved to an init.file so when the ESP8266 is booted up, it will run the program directly from the init.file automatically.
![save to init](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/save%20to%20init.jpg)

9.You can verify if the init.lua file is save to the ESP8266 by clicking on the reload button in the ESPlorer IDE.
![reload](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/reload.jpg)