The object [KML_Logger](https://github.com/NetanelAlbert/OopEx3-Map-Game/blob/master/src/gameClient/KML_Logger) is handling the writing of the game progress to a kml file.
You can open this file in Google earth and see the game Happens in [Ariel university](https://www.google.com/search?q=ariel&oq=ariel&aqs=chrome..69i57j69i60l3j69i65l2j69i60l2.1249j0j7&sourceid=chrome&ie=UTF-8&sxsrf=ACYBGNSXo4RD3kj5l1zT1cqeCsuCCIv9BA:1579465414023&npsic=0&rflfq=1&rlha=0&rllag=32103187,35207718,0&tbm=lcl&rldimm=3218268135409896706&lqi=CgVhcmllbFoOCgVhcmllbCIFYXJpZWw&phdesc=g_gl5XhYc2g&ved=2ahUKEwiIgMCXv5DnAhWS0eAKHWNyA90QvS4wB3oECAcQEg&rldoc=1&tbs=lrf:!1m4!1u2!2m2!2m1!1e1!2m1!1e2!3sIAE,lf:1,lf_ui:1&rlst=f#rlfi=hd:;si:;mv:[[32.105366955582014,35.208148620830684],[32.10061375656485,35.199608467327266],null,[32.102990386996616,35.203878544078975],17]) area.

see the [example](https://github.com/NetanelAlbert/OopEx3-Map-Game/blob/master/exampl.kml) kml file.
note: this created in my computer so the fruits & robots icons leed to my project adress.
it will cose that you'll see red X's instead. create one after you clone, ant it will look like the picture down below.

To use it, create one and then call **writeStatus()** few times in a second to save the robots and fruits place.

Then whene you finish, call **closeKml()**, and **save(String file_name)** to save the log to a file locally, or **log()** if you want to do somthing else (like send to server) with the KML String.

![log example](https://i.imgur.com/nZyVAWi.jpg)