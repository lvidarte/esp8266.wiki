[[imgs/switches.png]]

### Schematic

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/button/button.png]]

### Code

    from machine import Pin
    from time import sleep

    led = Pin(16, Pin.OUT)
    button = Pin(14, Pin.IN, Pin.PULL_UP)

    while True:

        # The value function returns the current level of the pin,
        # either 1 for a high logic level or 0 for a low logic level.
        # Notice how the button is at a high level (value returns 1) when
        # it's not pressed. This is because the pull-up resistor keeps the pin at
        # a high level when it's not connected to ground through the button.
        # When the button is pressed then the input pin connects to ground
        # and reads a low level (value returns 0).
        if not button.value():
            # Remember that the internal led turn on
            # when the pin is LOW
            led.low()
        else:
            led.high()

        sleep(.1)

### Pull Up resistor

With a pull-up resistor, the input pin will read a high state when the button is not pressed. In other words, a small amount of current is flowing between VCC and the input pin (not to ground), thus the input pin reads close to VCC. When the button is pressed, it connects the input pin directly to ground. The current flows through the resistor to ground, thus the input pin reads a low state.

<img src="https://cdn.sparkfun.com/assets/6/f/b/c/7/511568b6ce395f1b40000000.jpg" width="300" />

[Here](https://learn.sparkfun.com/tutorials/pull-up-resistors) is a good explanation about this circuit.

### Toggle a LED

    def led_toggle():
        led.value(not led.value())

    while True:
        if not button.value():
            led_toggle()
            time.sleep(.5)
