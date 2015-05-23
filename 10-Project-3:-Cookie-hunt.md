Our final project will take a sneak peek at the frontier of Internet of Things applications. This will feature a game where several ESP8266 devices all act as one server and each instance must be hunted for and discovered within a geographical area. The game will make use of a Javascript cookie, which will be shared among all of the ESP8266 devices, and used to track the level of completion of the participants.

**Learning Outcomes**
- Run the ESP8266 as a Wi-Fi Access Point (AP) and basic web server
- Learn how to pre-compile Lua scripts, to reduce their size on the device and to improve performance

1. Wire up your ESP-01 or ESP-12 to your PC and start up ESPlorer. You may want to format your device and restart it, if it contains a lot of files already and/or is set to run programs on booting up.

2. Let's have a look at the page we're serving (index_unminified.html), which contains html 5 and Javascript to maintain state through the use of the cookie:

'''html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8" />
    <title>Cookie Hunt</title>
    <!-- author: Edward Francis Gilbert
         date: Monday 4th May 2015 
         May the Fourth be with you -->
    <script type="text/javascript">
        // Put the station_id here
        // station ids start at 0 and are consecutive
        // make sure you declare the right number of total stations in functions.js
        var station_id = 2;
        var cookie = document.cookie;
    </script>
</head>
<body>
    <noscript>
        <h1>Please turn on Javascript!</h1>
        <p>This game requires Javascript in order to work. Please turn on Javascript in your browser settings and make sure cookies are enabled.</p>
    </noscript>
    <script type="text/javascript">

    </script>
</body>
</html>
'''