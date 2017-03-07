[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/led/led.png]]

    #include <Arduino.h>

    // D0 - Internal LED (GPIO16)

    void setup ()
    {
      pinMode(D0, OUTPUT);
    }

    void loop ()
    {
      digitalWrite(D0, HIGH);
      delay(1000);
      digitalWrite(D0, LOW);
      delay(1000);
    }

Checkout this PlatformIO project code [here](https://github.com/lvidarte/esp8266/tree/master/examples/led/src/c%2B%2B/led)