[[imgs/esp01.jpg]]

> Dimensions: 14.3 x 24.8 mm

### ESP-01 Pinout

[[imgs/esp01-pinout.jpg]]

### ESP8266 Bootloader Modes

The bootloader can go into a number of modes depending on the state of GPIOs 0, 2 and 15. The two useful modes are the UART download mode (for flashing new firmware) and the flash startup mode (which boots from flash).

| Mode                             | GPIO0 | GPIO2 | GPIO15 |
|----------------------------------|--------|--------|---------|
| UART Download Mode (Programming) |   0    |   1    |    0    |
| Flash Startup (Normal)           |   1    |   1    |    0    |
| SD-Card Boot                     |   0    |   0    |    1    |

> CH_PD (or EN) Chip enable. Should be high for normal operation.<br />
> GPIO15 is connected to GND on ESP-01.

### Wiring the ESP-01 with only a CP2102 (Programming Mode)

[[imgs/esp01-cp2102.jpg]]

### ESP-01 Models

There are two version of ESP-01 module, the only difference is the size of the flash memory. The **blue module** has 512 Kb, and the **black module** has 1MB of flash:

[[imgs/esp01-models.jpg]]

[[imgs/esp01-models-flash.png]]