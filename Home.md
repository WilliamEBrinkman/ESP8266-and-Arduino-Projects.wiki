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

   4.  Using the ultrasonic sensor distance, this can also help determine the status of the car, if it is in the garage our out.

![Screen Shot from Browser](https://github.com/WilliamEBrinkman/ESP8266-and-Arduino-Projects/blob/master/ScreenShot.JPG)

A future enhancement may be to add + and - buttons to the project so the alarm hours can be changed on the browser.
Another change could be another alarm to provide "On during" then "OFF" for lighting a flagpole or opening/closing drapes.

![Wemos](https://github.com/WilliamEBrinkman/ESP8266-and-Arduino-Projects/blob/master/Wemos.JPG)

