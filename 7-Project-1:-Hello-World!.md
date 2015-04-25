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

In this section the objective is to connect the ESP8266 to an access point and host a webserver within that can control the GPIO pin from an end device. It will also cover how to broadcast the ESP8266 own SSID so other devices can connect to it and access the hosted webserver. At this point you should be able to send command to the ESP8266 and turn LED on/off.

1.Start by coding using ESPlorer IDE with the ESP8266 connected. There are 3 Wi-Fi mode that can be set on the ESP8266, wifi.STATION, wifi.SOFTAP, and wifi.STATIONAP. In this section we are going to cover on all 3 modes.   
wifi.STATION is to connect to the access point mainly to gain internet access.   
wifi.SOFTAP is broadcasting its own access point and create a local area network when a device connect to it.   
wifi.STATIONAP is a combination of both wifi.STATION and wifi.SOFTAP mode.

Depending on what you want to achieve, the following ways on how to setup the mode are as follow.  
**Note: Replace the ‘SSID’ and ‘password’ to your own access point network connection.**

Set STATION mode:   

	wifi.setmode(wifi.STATION) -- set mode as station 
	wifi.sta.config("SSID","password") -- configure network credential to connect to access point network

Set SOFTAP mode:   

	wifi.setmode(wifi.SOFTAP) -- set mode as access point
	wifi.ap.config({ssid= "ESP_TEST", pwd="123456789"}) -- configure own SSID as ‘ESP_TEST’ and password of ‘123456789’
	
Set STATIONAP mode:   

	wifi.setmode(wifi. STATIONAP) -- set mode to station access point
	wifi.sta.config("SSID","password") -- configure network credential to connect to access point network
	wifi.ap.config({ssid= "ESP_TEST", pwd="123456789"}) -- configure own SSID as ‘ESP_TEST’ and password of ‘123456789’

To determine what mode you are in, mode 1 - STATION, mode 2 - SOFTAP, mode 3 - STATIONAP.  
Use this command:   
	
	print(wifi.getmode())

2.To check if the ESP8266 is connected to the access point. The ip address, subnet mask, and gateway ip address will be shown using the following command. Some useful commands can also be found at the ESPlorer right panel at the bottom.
If in STATION mode:

	print(wifi.sta.getip()) -- show ip address that have been assign to the device

If in SOFTAP mode:

	print(wifi.ap.getip()) -- show ip address that have been assign to the device
![check IP address](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/check%20ip%20address.png)
![commands](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/shortcut%20commands.png)

3.Once verifying that the ip address is assigned to the ESP8266. A simple http webserver can be created on the ESP8266 and host to any device connected to it.
Copy the following code to the ESPlorer:

	srv=net.createServer(net.TCP)
	srv:listen(80,function(conn)
    	conn:on("receive",function(conn,payload)
        	print(payload)
       		conn:send("<h1> Hello, NodeMcu.</h1>")
    	end)
		conn:on("sent",function(conn) conn:close() end)
	end)

4.To test if the webserver is working, open a web browser and type the ip address of the ESP8266 assigned to it on the URL. Go to step 2 to verify the ip address. If using the SOFTAP mode, make sure the device you want to check the webserver is connected to the ESP8266 broadcast SSID.
![simple http](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/simple%20http.png)

5.From the ESPlorer IDE it can be seen that the device is accessing the webserver that has been created on the ESP8266.
![web access](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/web%20access.png)

6.To make the ESP8266 be a web enabled LED, the webserver need to be adjusted to allow connected device to toggle the LED by using the following code. It is also provided in the examples codes.  
**Note: Remember to replace the ‘SSID’ and ‘password’ to your own access point network connection.**

	wifi.setmode(wifi.STATIONAP);
	wifi.sta.config("SSID","password");
	wifi.ap.config({ssid="ESP_TEST",pwd="123456789"});
	gpio.mode(1, gpio.OUTPUT)
	srv=net.createServer(net.TCP) 
	srv:listen(80,function(conn) 
    conn:on("receive", function(client,request)
        local buf = "";
        local _, _, method, path, vars = string.find(request, "([A-Z]+) (.+)?(.+) HTTP");
        if(method == nil)then 
            _, _, method, path = string.find(request, "([A-Z]+) (.+) HTTP"); 
        end
        local _GET = {}
        if (vars ~= nil)then 
            for k, v in string.gmatch(vars, "(%w+)=(%w+)&*") do 
                _GET[k] = v 
            end 
        end
        buf = buf.."<h1> Hello, NodeMcu.</h1><form src=\"/\">Turn PIN1 <select name=\"pin\" onchange=\"form.submit()\">";
        local _on,_off = "",""
        if(_GET.pin == "ON")then
              _on = " selected=true";
              gpio.write(1, gpio.HIGH);
        elseif(_GET.pin == "OFF")then
              _off = " selected=\"true\"";
              gpio.write(1, gpio.LOW);
        end
        buf = buf.."<option".._on..">ON</option><option".._off..">OFF</option></select></form>";
        client:send(buf);
        client:close();
        collectgarbage();
    end)
	end)

7.Test it in the same way at step 4. Open the web browser and use the ESP8266 ip address at the URL to access the webserver. This time the option of turning the LED on/off can be seen.
![web toggle](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/web%20toggle.png)

8.As you may notice from the previous section of the guide. After program the ESP8266 the code will disappear when disconnecting the ESP8266 unless you save the file. Here we will show you how to run the file even after the ESP8266 has been disconnected from the computer by saving it to the init.lua file. By saving to this file, the ESP8266 will boot up and run the code in the file.
![save to init](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/save%20to%20init.png)

9.You can verify if the init.lua file is save to the ESP8266 by clicking on the reload button in the ESPlorer IDE.
![reload](https://github.com/664306x/swin.edu.au-esp8266/blob/master/guide_pictures/Blink%20LED/reload.png)

###Outcome:
* Able to code simple LUA scrpit to control the GPIO pins to turn the LED on/off
* Able to load samples code into the ESPlorer IDE and save working codes
* Able to identify corresponding IO index to GPIO pins