# Welcome to the Desktop Clock 3 wiki!

### /////// Requirements for Desktop Clock version 3.0 ////////
* Display : 1.8 Color TFT LCD
* Clock : RTC Module DS3231
  * Keep time and hold power without for outside power.
  * Auto Adjust time or location with Network Time Protocol.
* Temperature sensor : DS3231 built-in sensor
  * Display temperature value
* Lighting sensor
  * Adjust display contrast
* WiFi : ESP8266
  * Connecting Network Time Protocol server
  * Connecting IoT platform
  * Select WiFi network and save connection information
* IoT Platform : Blynk
  * Monitor Temperature from Mobile Device
  * Record to Cloud database

### /////////////////////////////////////////////////////////////////

### History


### 2019/3/30
Implemented RTC module(DS3231) and CDS(Lighting sensor).
Implemented a touch sensor and controls the display ON/OFF.

![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19033002.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19033003.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/20190330.gif)

### 2019/3/16
Check the LCD display to work with the sample program.
Using the Adafruit-ST7735-Library　[https://github.com/adafruit/Adafruit-ST7735-Library/](https://github.com/adafruit/Adafruit-ST7735-Library/)

![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19031602.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19031601.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/20190316.gif)
