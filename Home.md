# Welcome to the Desktop Clock 3 wiki!

### /////// Requirements for Desktop Clock version 3.0 ////////
* Display : 1.8 Color TFT LCD
  * [x] Display date time.
　* [x] Display temperature and lighting value.
* Clock : RTC Module DS3231
  * [x] Keep time and hold power without for outside power.
* Temperature sensor : DS3231 built-in sensor
  * [x] Get temperature value
* Lighting sensor
  * [x] Adjust display brightness
* WiFi : ESP8266
  * [x] Connecting Network Time Protocol server
  * [x] Connecting IoT platform
  * [x] Select WiFi network and save connection information
  * [x] Adjust timezone.
* IoT Platform : Blynk
  * [x] Monitor Temperature from Mobile Device
  * [x] Record to Cloud database

### /////////////////////////////////////////////////////////////////

### History

### 2019/5/3
Finished !

### 2019/4/25
I ordered 3D print parts as 2nd try with improved shape.  
* Export STL data with increased model accuracy  
* Add Front panel mounting holes  
* Increase the height of the rib shape.


### 2019/4/24
Work with the cloud on the Blynk IoT platform.
View sensor values and trends in your smartphone Blynk app.


### 2019/4/20
Get the time from the NTP server.  
Synchronize the got latest time to the RTC module.  
Reflects the time zone set in the "WiFiManager" library custom parameter.

### 2019/4/17
Connect to the Internet with WiFi  
The SSID and password can be changed using the library "WiFiManager".  
[https://github.com/tzapu/WiFiManager](https://github.com/tzapu/WiFiManager)

### 2019/4/6
Assemble the electronic components.

![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19040604.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19040608.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19040606.jpg)

### 2019/4/4
Before I ordered 3D print, I sent 3D data to several stores and heard the unit price.
The Price was different for each shop. 
* Shop A 100CNY/15USD
* Shop B 200CNY/30USD
* Shop C 80CNY/12USD
* Shop D 17CNY/2.5USD  

Of course I bought at "Shop D". And it arrived 3 days later.

![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19033102.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19033101.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19033103.jpg)

### 2019/4/1
Modeling with 3DCAD Software and order the enclosure in 3D print.

![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19032901.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19032902.jpg)
![](https://raw.githubusercontent.com/wiki/abuqing/Desktop_Clock3/github19032903.gif)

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
