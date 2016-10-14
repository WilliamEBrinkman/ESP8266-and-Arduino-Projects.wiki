Welcome to the ESP8266-and-Arduino-Projects wiki!

The ESP8266 has built in wifi capability as well as much more included RAM than the standard Arduino Uno.

This project tries to capture the advantage of both of these features.

Bill of Materials:

BOM  -$10.50 USD at time of initial build Oct - 2016
*  1 - Esp8266 - Wemos D1R2 https://www.wemos.cc/product/d1.html                  $7.50
*  1 - HC-SR04 Ultrasonic Ranging Sensor Ultrasonic Module For Arduino            $1.50 
*  1 - 5V 1 Channel Relay Module Board For Arduino PIC AVR DSP ARM                $1.50
*  0 - assorted wires and basic tools for arduino projects  

ESP8266 setup

   1.  Need to have available in the Arduino IDE under "Tools" a program called "ESP8266 Sketch Data Upload".
[Instructions](https://github.com/esp8266/arduino-esp8266fs-plugin)

   2. The usage instructions are pretty clear.  To reinterate, the Arduino Specific Project Folder contains the *.ino as well as a folder known as data.  The data folder contains the index.html.

Once the project is open with the arduino, selecting "Tools" -> "Esp8266 Sketch Data Upload"  will take the contents of the data folder and transfer them to the flash memory.

   3.  Select the correct board and pay attention to what comm port is assigned the Esp8266 controller

FEATURES

   1.  Most Garage door opener posts do not have a default close time for the garage door.  

   2.  This program will set the internal clock on the ESP8266 by using NTP protocol. This internal clock was found to be accurate to a second over a 6 hour span.  Renew of the time sync is scheduled every four hours in the sketch in a variable called sync_int.

   3.  Two alarms are generated.  First (ALARMtzs) checks everyday at 1 am London time to determine if the time shift has occurred between Daylight Savings and Standard time.  Second alarm (ALARMr1) pulses the closing relay at a specified time if the door is still open.  

   4.  Using the ultrasonic sensor distance, this can also help determine the status of the car, if it is in the garage or out.

![Screen Shot from Browser](https://github.com/WilliamEBrinkman/ESP8266-and-Arduino-Projects/blob/master/ScreenShot.JPG)

To use the program, examine the Browser page and the Door Status.  If the door is in the wrong state, UP or DOWN, check the box for Relay.  The box should remain checked for about 12 seconds while the door moved to the opposite state.  The status of the door will indicate "MOVING".  The checkbox should un-check itself and be ready to toggle to the opposite state.

The distance from the roof is measured by an ultrasonic sensor.  When the door is up and very close to the ceiling, the range detected should be less than 10 inches and the car will be hidden from the sensor.  Once the moving door starts down the track, eventually the sensor is able to detect the next closest object to the floor which may be the car.  If the car is gone, the floor distance is calculated.  Variables door_up and door_down may need to be changed to reflect the conditions in your garage.

Each 2 seconds, the browser client request an XML update from the Esp8266 server.  The formatted data is sent back to the client browse for incorporation into the fields on the left.  Browser Chrome has indicated the operation takes a little over a second to complete so decreasing the time for data requests below 1 second may cause problems with requests overrunning returns causing an eventual Esp8266 software crash.  Most of the return data XML build is done immediately after sending the completed XML status data.  This was done for speed of completion and the maximum oldness (is that a word?) would only be 4 seconds out of phase with real time.  (This is a garage door we are controlling, hopefully not a critical system requiring real time data.)

Testing to verify this code works has been done on PC browsers Chrome, Edge, and Firefox.  Phone browsers testing has occurred on an iphone using both safari and chrome, and several android phones.  This version has shown no problems with any tested browser. (Please see Starting Electronics tutorial and discussion for other observations. [tutorial]  (https://startingelectronics.org/tutorials/arduino/ethernet-shield-web-server-tutorial/SD-card-IO/)

Libraries and download location are listed in the source code and listed here as well.

FS.h             library used to load files into the RAM memory of the ESP (DOES NOT TURN RED)  part of core

ESP8266WiFi.h    https://github.com/esp8266/Arduino

WiFiUdp.h        https://github.com/esp8266/Arduino

TimeLib.h        https://github.com/PaulStoffregen/Time

Timezone.h       https://github.com/JChristensen/Timezone

TimeAlarms.h     https://github.com/PaulStoffregen/TimeAlarms

NewPing.h        http://playground.arduino.cc/Code/NewPing



A future enhancement may be to add + and - buttons to the project so the alarm hours can be changed on the browser.
Another change could be another alarm to provide "On during" then "OFF" for lighting a flagpole or opening/closing drapes.

![Wemos](https://github.com/WilliamEBrinkman/ESP8266-and-Arduino-Projects/blob/master/Wemos.JPG)

References:

Starting Electronics Tutorial SD Card Web Server I/O

  _https://startingelectronics.org/tutorials/arduino/ethernet-shield-web-server-tutorial/SD-card-IO/_

John Murphy discussion in the above tutorial comment section.

John Murphy ESP8266 porting of the above Starting Electronics Tutorial

   _https://bitbucket.org/hystericallyMad/esp8266-web-server_

Arduino Cookbook 2nd Edition

  Sketch 12.4  Using Arduino as a Clock

  Sketch 12.5  Creating an Alarm to Preiodically Call a Function

  Sketch 15.14  Getting the Time from an Internet Time Server

Time Zone information pulled from JChristensen github page

   _https://github.com/JChristensen/Timezone_