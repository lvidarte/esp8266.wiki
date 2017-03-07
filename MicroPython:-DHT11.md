The DHT11 is a temperature and humidity sensor

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/dht11/dht11.png]]

    >>> from machine import Pin
    >>> from dht import DHT11
    >>> d = DHT11(Pin(14))
    >>> d.measure()
    >>> d.temperature()
    28
    >>> d.humidity()
    16