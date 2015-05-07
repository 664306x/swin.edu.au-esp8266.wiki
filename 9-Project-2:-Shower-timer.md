# Project Description

The most common place for falls in the home is in the bathroom. In order to embrace internet of things with the goal of increasing safety in the home and giving greater independence to the elderly or people with disabilities, the bathroom is probably the best place to start.

When the shower is used, the body is exposed to hot temperatures typically in the range of 30 to 40 degrees Celsius. Whilst young or otherwise healthy people can tolerate this almost indefinably, such exposure is straining on the elderly. Compacted with the fact that most dementia suffers are elderly, this can be a dangerous risk for them. It has been observed that dementia suffers may forget how long they have been in the shower, and thus unintentional over expose themselves.

This project aims to build a sensor that can determine presence in a shower stall, and determine whether the shower is running. After a defined time limit, a beep will issue (for proof of concept) giving indication of time spent. After a subsequent defined time limit, a message will be logged on an external server so that medical staff can be aware that there patient has been exposed and how frequently.

# Outcomes

By completing this project, you should gain knowledge about using the ESP8266 in,
- The use of, and writing a state machine.
- Using a framework code to save time when writing an ESP8266 application.
- Interacting with digital sensors in the interrupt and output modes.
- Use of the NodeMCU timer functions.
- Using the MQTT protocol.
- ...

# On State Machines

_if you are already familiar with the concept of a state machine, feel free to skip this section_

(simplified from Wikipedia) A Finite State Machine is an abstract machine that can be in one of a finite number of states, in only one state at a time. 
- The state it is in at any given time is called the **current state**. 
- It can change from one state to another via a **transition**. Transitions are defined by the designer. 
- A particular FSM is defined by a list of its states, and the triggering condition for each transition.

Using a state machine helps in designing our ESP8266 projects that use 1 to many sensors, as we can more easily keep track of all the different situations the setup might find itself in.

_<shower timer project state machine image goes here>_ (todo)

