[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/led/led.png]]

### Code

    from machine import Pin
    from time import sleep

    # GPIO16 (D0) is the internal LED for NodeMCU
    led = Pin(16, Pin.OUT)

    # The internal LED turn on when the pin is LOW
    while True:
        led.high()
        sleep(1)
        led.low()
        sleep(1)

[[imgs/nodemcu_led.gif]]

[Here](https://github.com/nodemcu/nodemcu-devkit-v1.0/issues/16#issuecomment-244625860) is the reason why the built in led turn on when Pin 16 is Low :)

### Toggle a LED

    def led_toggle():
        led.value(not led.value())