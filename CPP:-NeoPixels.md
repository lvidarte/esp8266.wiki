NeoPixels, also known as WS2812 LEDs, are full-colour LEDs that are connected in serial, are individually addressable, and can have their red, green and blue components set between 0 and 255. They require precise timing to control them and there is a special neopixel module to do just this.

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/neopixels/neopixels.png]]

## PlatformIO lib installation

We need the [Neopixel Adafruit library](https://github.com/adafruit/Adafruit_NeoPixel), but it is easy with PlatformIO from command line:

    $ platformio lib install https://github.com/adafruit/Adafruit_NeoPixel.git
    Library Storage: /home/lvidarte/Projects/esp8266/NeoPixels/.piolibdeps
    LibraryManager: Installing Adafruit_NeoPixel
    git version 2.7.4
    Cloning into '/home/lvidarte/Projects/esp8266/NeoPixels/.piolibdeps/installing-tuhmeX-package'...
    remote: Counting objects: 23, done.
    remote: Compressing objects: 100% (22/22), done.
    remote: Total 23 (delta 1), reused 11 (delta 0), pack-reused 0
    Unpacking objects: 100% (23/23), done.
    Checking connectivity... done.

## Code
