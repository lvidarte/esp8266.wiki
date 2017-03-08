The SDD1306 is a driver for Oled Displays.

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/sdd1306/sdd1306.png]]

### Download the project

Checkout this PlatformIO project code [here](https://github.com/lvidarte/esp8266/tree/master/examples/sdd1306/src/c%2B%2B/sdd1306).

### Libs installation

We need the following library https://libraries.io/platformio/SSD1306

    $ platformio lib install 562
    Library Storage: /home/lvidarte/Projects/Arduino/SSD1306/.piolibdeps
    LibraryManager: Installing id=562
    Downloading  [####################################]  100%          
    Unpacking  [####################################]  100%
    ESP8266_SSD1306 @ 3.2.5 has been successfully installed!


### Code

    #include <SSD1306.h>

    #define SDA 4
    #define SCL 5

    SSD1306 display(0x3c, SDA, SCL);

    void setup ()
    {
      display.init();
      display.flipScreenVertically();

      display.clear();
      display.drawString(0, 0, "Hello");
      display.drawString(0, 10, "World");

      display.drawCircle(50, 30, 10);
      display.drawRect(10, 30, 10, 10);
      display.display();
    }

    void loop ()
    {
    }

[[imgs/sdd1306.png]]