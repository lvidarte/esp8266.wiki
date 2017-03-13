We will be use the NodeMCU development kit in this workshop, so we will be using the ESP12E module :)

[[imgs/esp12e.png]]

In the size of 24 x 16 mm, the [ESP12E](https://mintbox.in/media/esp-12e.pdf) has a ESP8266 core processor, with a module of 4MB of flash memory. Also it has 22 pins and a on board printed antenna. It also has a built-in LED which is directly connected to the UART TX line. You can use the TX pin as GPIO1 to control the LED, but only if you don't use UART.

### ESP12E Pinout

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/rgb-lamp/esp12e-pinout.jpg]]

### ESP8266 Bootloader Modes

The bootloader can go into a number of modes depending on the state of GPIOs 0, 2 and 15. The two useful modes are the UART download mode (for flashing new firmware) and the flash startup mode (which boots from flash).

| Mode                             | GPIO0 | GPIO2 | GPIO15 |
|----------------------------------|--------|--------|---------|
| UART Download Mode (Programming) |   0    |   1    |    0    |
| Flash Startup (Normal)           |   1    |   1    |    0    |
| SD-Card Boot                     |   0    |   0    |    1    |

> CH_PD (or EN) Chip enable. Should be high for normal operation.

### Wiring the ESP12E with external power and USB programmer (Programming Mode)

[[imgs/ESP8266_12_wiring.png]]

### Wirring the ESP12E with only a CP2102 (Programming Mode)

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/rgb-lamp/rgb-lamp-esp12e-programming.png]]

### Wirring the ESP12E with only a CP2102 (Normal Mode)

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/rgb-lamp/rgb-lamp-esp12e-normal.png]]
