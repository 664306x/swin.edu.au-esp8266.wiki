## Communicating with the chip over a serial connection

The ESP8266 is a microcontroller - a small computer on a single integrated circuit containing a processor core, memory and input/output peripherals. To load your programs into memory, you communicate with it using a serial connection. There are several ways to accomplish this, but by far the easiest is to use a USB to Serial adapter. We will cover some of the common adapters available, and how to use them, in the next section.

## Need for flashing and the flashing process

The ESP8266 also has flash memory. The flash memory of the device when you purchase it will contain whatever firmware the manufacturer has decided to put on it. If it isn't to your taste, you can change it easily by starting up the device in flash mode, and sending a different firmware to the device using the serial connection. For following this guide, NodeMCU will be installed on the device, which will allow us to build Lua scripts, and control the hardware aspects of the device using the Application Programming Interface (API). We will be using a cross-platform program called esptool to handle flashing of the device.

## The NodeMCU Lua interpreter and API

NodeMCU is an open source project that has sprung up in the wake of the ESP8266's release, that promises faster and easier programming of the device than using the native Software Development Kit (SDK). NodeMCU provides an interpreter for Lua, a simple and very lightweight scripting language. This means no compilation is needed to program the device*. The other feature it provides is an Application Programming Interface (API). This is essentially a library of functions that allow you to access the features of the device such as input and output pins, timers and networking. We've used NodeMCU for this guide because, as of writing, it is by far the easiest way to program the ESP8266.

\* You can however, compile your own scripts if you want to.

## The ESPlorer IDE

Once the device has been flashed with the NodeMCU image, the workflow for programming involves establishing a serial connection, loading your Lua scripts onto the device, telling the device to run the scripts and then repeating this process as bugs are discovered and fixed. Doing this manually is tiresome, and fortunately not necessary, as several Integrated Development Environments (IDEs) have been built specifically for programming the ESP8266. This guide will make use of ESPlorer, an open source and cross-platform IDE. This features an in-built editor with Lua and NodeMCU syntax highlighting, and allows you to establish a serial connection to the device, send scripts and get information from it using a graphical interface.