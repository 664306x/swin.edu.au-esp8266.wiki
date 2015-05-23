Our final project will take a sneak peek at the frontier of Internet of Things applications. This will feature a game where several ESP8266 devices all act as one server and each instance must be hunted for and discovered within a geographical area. The game will make use of a Javascript cookie, which will be shared among all of the ESP8266 devices, and used to track the level of completion of the participants.

**Learning Outcomes**
- Run the ESP8266 as a Wi-Fi Access Point (AP) and basic web server
- Learn how to pre-compile Lua scripts, to reduce their size on the device and to improve performance

1. Wire up your ESP-01 or ESP-12 to your PC and start up ESPlorer. You may want to format your device and restart it, if it contains a lot of files already and/or is set to run programs on booting up.

2. Let's have a look at the page we're serving (index.html), which contains html 5 and Javascript to maintain state through the use of the cookie:

```html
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
        "use strict";function max_score(o){for(var e=0,t=0;o>t;t++)e+=Math.pow(2,t);return e}function get_tally(o,e){for(var t=0,i=0;e>i;i++)Math.pow(2,i)&o&&t++;return t}function split_cookie(){split_cookie={};var o,e;o=cookie.split("&");for(var t=0;
t<o.length;t++)e=o[t].split("="),split_cookie[e[0] ]=e[1];return split_cookie}function get_rating(o,e){var t,i=o/e;return.25>i?t="Prefer ice cream":.5>i?t="Connoisseur":.75>i?t="Aficionado":1>i?t="Maniac":1==i&&(t="Monster!"),t}
function write_page(o,e){var t=new Date,i=Math.pow(2,o),n=split_cookie(),r=(n.name,parseInt(n.score));t.setTime(parseInt(t.getTime()+COOKIE_LIFETIME)),r?i&r?(document.write("<h1>Welcome back</h1>"),
document.write("<p>You've already found this cookie. Keep looking for the rest!</p>")):(r+=i,document.cookie="name=cookie_hunt&score="+r+"; expires="+t.toGMTString(),
                                                                                        document.write(r==max_score(e)?"<h1>Congratulations - you found all the cookies!</h1>":"<h1>You've found another cookie!</h1>")):(r=i,
document.cookie="name=cookie_hunt&score="+r+"; expires="+t.toGMTString(),document.write("<h1>You found your first cookie!</h1>"),document.write("<p>Finish the game by collecting all the cookies</p>")),
document.write("<p>You've found "+get_tally(r,e)+" out of "+e+" cookies. Your cookie rating is: "+get_rating(get_tally(r,e),e)+"</p>")}var total_stations=3,COOKIE_LIFETIME=864e5;window.onload=write_page(station_id,total_stations,cookie);
    </script>
</body>
</html>
```
