Flash firmware to ESP8266 with [ESP8266Flasher](https://github.com/nodemcu/nodemcu-flasher/blob/master/Win64/Release/ESP8266Flasher.exe?raw=true),
use custom build from [NodeMCU custom builds](https://nodemcu-build.com/), 1.5.4.1-final (frozen, for 512KB modules) with the default selection is working for this project.

Program ESP8266 with the Arduino IDE:
* Additional Board Administration URLs: http://arduino.esp8266.com/stable/package_esp8266com_index.json (find details here: http://www.mikrocontroller-elektronik.de/nodemcu-esp8266-tutorial-wlan-board-arduino-ide/)
* Add additional board with board administrator "esp8266"
* Select COM Port.
* Select Board "NodeMCU 1.0 (ESP-12E Module)" did it for me.
* Add libraries "Adafruit Unified Sensor", "DHT sensor library"

Use [dweet.io](http://dweet.io) to push the sensor data (see [dweet_TempHumidity.ino](https://github.com/fbeckman/sensordatamap/blob/master/dweet_TempHumidity.ino) script in code section)


https://github.com/buglabs/node-dweetio
https://developers.google.com/maps/documentation/javascript/tutorial?hl=de