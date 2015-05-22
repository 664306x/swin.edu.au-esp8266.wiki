This section will demonstrate how to call and use the music library which was created as part of the project.

**Learning Outcomes**
- Calling functions from modules
- PWM

1. Connect an internet computer speaker(square wave triggered speaker) to a GPIO pin of the ESP8266. We are using GPIO12 in the code examples. The ground pin goes to ground, the positive pin to the GPIO.
2. Connect the ESP8266 to your computer via serial connection.
3. Power the ESP8266.
4. Open the code [notes.lua](https://github.com/664306x/swin.edu.au-esp8266/blob/master/music/notes.lua) in ESPlorer.
5. Press '**save** to ESP.
    1. If you get an error 'not enough memory' then try,
    2. file.format() **You will lose any scripts saved to the esp8266**
    3. node.restart()
6. Open the code [music.lua](https://github.com/664306x/swin.edu.au-esp8266/blob/master/music/music.lua) in ESPlorer.
7. Press '**save** to ESP.
8. The library is now installed on our ESP8266. You can choose to compile it if you like.
9. To use the library, insert code like below into your program.

```lua
notes = require('notes')    --create a reference to the library
music = require('music')    --create a reference to the library

--build your melody!
music.addToMelody('C',4, 4,100)   
music.addToMelody('DS',4 , 4,100)
music.addToMelody('AS',4 , 3,1000)

music.setPWMPin(6)          --set which pin your speaker is plugged into
music.play()                --play the tune until its end.
``` 

10. More information is available in the [API](https://github.com/664306x/swin.edu.au-esp8266/blob/master/music/API.md)  
**Note:** The reason notes and music are in seperate files is to save memory. In this fashion, you can create a single reference to notes, and multiple references to music. Then by connecting a second speaker on a different pin, you could have polyphonic music.