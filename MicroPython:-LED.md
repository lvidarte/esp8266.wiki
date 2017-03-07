[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/led/led.png]]

    from machine import Pin
    from time import sleep

    led = Pin(16, Pin.OUT)

    while True:
        led.high()
        sleep(1)
        led.low()
        sleep(1)