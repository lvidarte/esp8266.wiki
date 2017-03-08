To programming ESP8266 with C++ you have two options

* [The native SDK by Espressif](https://github.com/espressif/ESP8266_RTOS_SDK)
* [The Arduino core for ESP8266](https://github.com/esp8266/Arduino)

The SDK by Espressif is [bit difficult](https://github.com/esp8266/esp8266-wiki/wiki/Toolchain), there is not enough documentation and you cannot use directly all the Arduino libraries already written, so we will use the ESP8266 Arduino core.

## ESP8266 Arduino core

The **ESP8266 Arduino core project** brings support for ESP8266 chip to the Arduino environment. It lets you write sketches using familiar Arduino functions and libraries, and run them directly on ESP8266, no external microcontroller required.

ESP8266 Arduino core comes with libraries to communicate over WiFi using TCP and UDP, set up HTTP, mDNS, SSDP, and DNS servers, do OTA updates, use a file system in flash memory, work with SD cards, servos, SPI and I2C peripherals.

Here you can view the documentation for the latest development version (out of this wiki):

- [Reference](https://github.com/esp8266/Arduino/blob/master/doc/reference.md)
- [Libraries](https://github.com/esp8266/Arduino/blob/master/doc/libraries.md)
- [File system](https://github.com/esp8266/Arduino/blob/master/doc/filesystem.md)
- [OTA update](https://github.com/esp8266/Arduino/blob/master/doc/ota_updates/readme.md)
- [Supported boards](https://github.com/esp8266/Arduino/blob/master/doc/boards.md)
- [FAQ / Trubleshooting](https://github.com/esp8266/Arduino/blob/master/doc/faq/readme.md)
- [Change log](https://github.com/esp8266/Arduino/blob/master/doc/changes.md)

## TOC

* [[Installation|CPP:-Installation]]
* [[Examples|CPP:-Examples]]
  * [[LED|CPP:-LED]]
  * [[Button|CPP:-Button]]
  * [[NeoPixels|CPP:-NeoPixels]]
  * [[DHT11|CPP:-DHT11]]
  * [[SDD1306|CPP:-SDD1306]]
  * [[SDCard|CPP:-SDCard]]
  * [[OTA|CPP:-OTA]]
  * [[AP|CPP:-AP]]
  * [[RGB Lamp|CPP:-RGB-Lamp]]
  * [[SG90|CPP:-Servo sg90]]
