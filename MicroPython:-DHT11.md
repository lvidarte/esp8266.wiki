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

### Making http requests with urequests

MicroPython has [urequest](https://github.com/micropython/micropython-lib/blob/master/urequests/urequests.py) which is very small port from the Python [Requests](http://docs.python-requests.org/en/master/) lib.

According the Phant documentation the request to send data 

    $ curl -X POST 'http://PHANT_HOST/input/PUBLIC_KEY' \
           -H 'Phant-Private-Key: PRIVATE_KEY' \
           -d 'temperature=91.4&humidity=86%25'

So to get this with urequest you have to do the following

    import urequests

    url = 'http://%s/input/%s' % (PHANT_HOST, PUBLIC_KEY)
    data = 'temperature=%d&humidity=%d' % (temperature, humidity)
    headers = {'Phant-Private-Key': PRIVATE_KEY}
    response = urequests.post(url, data=data, headers=headers)

    print(url, response.status_code, response.reason)

### Visualize the data

You can [make graphs with Google Charts](http://phant.io/graphing/google/2014/07/07/graphing-data/), just open the `html/weather.html` example file changing the 'phant_host` and `public_key` variables according to your settings. 
