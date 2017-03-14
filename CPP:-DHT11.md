The [DHT11](https://cdn-learn.adafruit.com/downloads/pdf/dht.pdf) is a temperature and humidity sensor.

[[imgs/dht11.jpg]]

### Schematic

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/dht11/dht11.png]]

### Download the project

Checkout this PlatformIO project code [here](https://github.com/lvidarte/esp8266/tree/master/examples/dht11/src/c%2B%2B/dht11).

### Libs installation

Install the following libraries

* https://github.com/adafruit/DHT-sensor-library
* https://github.com/adafruit/Adafruit_Sensor

<!-- -->

    $ platformio lib install \
      https://github.com/adafruit/DHT-sensor-library.git

<!-- -->

    $ platformio lib install \
      https://github.com/adafruit/Adafruit_Sensor.git

### Compilation

But... error on compiling

    In file included from .piolibdeps/DHT-sensor-library/DHT_U.cpp:22:0:
    .piolibdeps/DHT-sensor-library/DHT_U.h:25:29: fatal error: Adafruit_Sensor.h: No such file or directory
    #include <Adafruit_Sensor.h>
    ^
    compilation terminated.

There is a known issue with Adafruit libraries. The workaround solution is to add the following line to the `platformio.ini`

    lib_ldf_mode = 2

Then compile and open the serial monitor
