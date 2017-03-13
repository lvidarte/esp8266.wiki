The DHT11 is a temperature and humidity sensor

[[https://raw.githubusercontent.com/lvidarte/esp8266/master/examples/dht11/dht11.png]]

### The basic code is

    >>> from machine import Pin
    >>> from dht import DHT11
    >>> d = DHT11(Pin(14))
    >>> d.measure()
    >>> d.temperature()
    28
    >>> d.humidity()
    16

### Login the data with [[Phant]]

Download the server

    $ sudo npm install -g phant

Start the server

    $ phant
    phant http server running on port 8080
    phant telnet server running on port 8081

Go to the browser and open the [[http://localhost:8080]], then click on Create a data stream. Complete the Title with "ESP8266 Weather" and the Description with "ESP8266 Weather Station" for the new data stream and put the following fields: `temperature` and `humidity`. Then save and copy the public and private key (or download the keys as a JSON file).