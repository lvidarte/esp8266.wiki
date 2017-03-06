# MicroPython on the ESP8266: beautifully easy IoT

[[/imgs/micropython.jpg]]

[MicroPython](https://micropython.org/) is a lean and efficient implementation of the [Python 3 Programming Language](https://www.python.org/) that includes a small subset of the Python standard library and is optimized to run on microcontrollers and in constrained environments.

MicroPython aims to implement the Python 3.4 standard, and most of the features of MicroPython are identical to those described by the documentation at [docs.python.org](https://docs.python.org/3/).

* Site: [https://micropython.org/](https://micropython.org/)
* Micropython on the ESP8266 Video by Damien George [https://youtu.be/EZyrDQYlbns](https://youtu.be/EZyrDQYlbns)
* Documentation: [http://docs.micropython.org/en/latest/esp8266/](http://docs.micropython.org/en/latest/esp8266/)
* Micropython v1.8.2 contents: [http://docs.micropython.org/en/v1.8.2/esp8266/esp8266_contents.html](http://docs.micropython.org/en/v1.8.2/esp8266/esp8266_contents.html)
* Github: [https://github.com/micropython/micropython](https://github.com/micropython/micropython)
* Kickstarter Updates: [https://www.kickstarter.com/projects/214379695/micropython-on-the-esp8266-beautifully-easy-iot/updates](https://www.kickstarter.com/projects/214379695/micropython-on-the-esp8266-beautifully-easy-iot/updates)
* Try micropython live!: [http://micropython.org/live/](http://micropython.org/live/)
* Microcontrollers with micropython: [https://www.pycom.io/](https://www.pycom.io/)

## 1. Installation

### 1.1 Download the firmware

    $ curl -O -J http://micropython.org/resources/firmware/esp8266-20170108-v1.8.7.bin

### 1.2. Firmware install

    $ pip install esptool

<!-- -->

    $ esptool.py --port /dev/ttyUSB0 erase_flash
    esptool.py v1.3
    Connecting....
    Running Cesanta flasher stub...
    Erasing flash (this may take a while)...
    Erase took 9.2 seconds

<!-- -->

    $ esptool.py -p /dev/ttyUSB0 write_flash -fm dio -fs 32m 0x00000 esp8266-20170108-v1.8.7.bin 
    esptool.py v1.3
    Connecting....
    Running Cesanta flasher stub...
    Flash params set to 0x0240
    Wrote 589824 bytes at 0x0 in 51.3 seconds (92.0 kbit/s)...
    Leaving…

## 2. Getting a MicroPython REPL prompt

REPL stands for [Read Evaluate Print Loop](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop), and is the name given to the interactive MicroPython prompt that you can access on the ESP8266. Using the REPL is by far the easiest way to test out your code and run commands.

> Also known as an interactive toplevel or language shell, REPL is a simple, interactive computer programming environment that takes single user inputs (i.e. single expressions), evaluates them, and returns the result to the user; a program written in a REPL environment is executed piecewise.
>
> [https://repl.it/](https://repl.it/) - Online REPL, Compiler & IDE

There are two ways to access the REPL: either via a wired connection through the UART serial port, or via WiFi.

### 2.1. REPL over the serial port

The REPL is always available on the UART0 serial peripheral, which is connected to the pins GPIO1 for TX and GPIO3 for RX. The baudrate of the REPL is 115200.

Using screen

    $ screen /dev/ttyUSB0 115200
    MicroPython v1.8.7-7-gb5a1a20a3 on 2017-01-09; ESP module with ESP8266
    Type "help()" for more information.
    >>>

Using picocom

    $ picocom -b115200 -ep /dev/ttyUSB0
    picocom v1.7

    port is        : /dev/ttyUSB0
    flowcontrol    : none
    baudrate is    : 115200
    parity is      : none
    databits are   : 8
    escape is      : C-p
    local echo is  : no
    noinit is      : no
    noreset is     : no
    nolock is      : no
    send_cmd is    : sz -vv
    receive_cmd is : rz -vv
    imap is        : 
    omap is        : 
    emap is        : crcrlf,delbs,

    Removing stale lock: /var/lock/LCK..ttyUSB0
    Terminal ready

Testing

    >>> print("hello world")
    hello world

### 2.2. WebREPL - REPL prompt over WiFi

WebREPL allows you to use the Python prompt over WiFi, connecting through a browser. The latest versions of Firefox and Chrome are supported.

For your convenience, WebREPL client is hosted at [http://micropython.org/webrepl](http://micropython.org/webrepl). Alternatively, you can install it locally from the the GitHub repository [https://github.com/micropython/webrepl](https://github.com/micropython/webrepl).

Before connecting to WebREPL, you should set a password and enable it via a normal serial connection.

    >>> import webrepl_setup

Follow the on-screen instructions and prompts. To make any changes active, you will need to reboot your device. After reboot you will see something like this

    WebREPL daemon started on ws://192.168.4.1:8266
    Started webrepl in normal mode
    could not open file 'main.py' for reading

    MicroPython v1.8.7-7-gb5a1a20a3 on 2017-01-09; ESP module with ESP8266
    Type "help()" for more information.
    >>> 

To use WebREPL connect your computer to the ESP8266’s access point (ssid: MicroPython-xxxxxx, pass: micropythoN).

### 2.3. Using the REPL

Once you have a prompt you can start experimenting! Anything you type at the prompt will be executed after you press the Enter key. MicroPython will run the code that you enter and print the result (if there is one). If there is an error with the text that you enter then an error message is printed.

    >>> print('hello esp8266!')
    hello esp8266!

If your board has an LED attached to GPIO2 (the ESP-12 modules do) then you can turn it on and off using the following code:

    >>> import machine, time
    >>> pin = machine.Pin(2, machine.Pin.OUT)
    >>> pin.high()
    >>> pin.low()

### 2.3.1. Line editing

* Left and Right keys to move the cursor
* Delete and Backspace keys
* Input history with Up and Down keys
* Tab completion
* Line continuation and auto-indent
* Paste mode (Ctrl-E)
* Soft reset (Ctrl-D)

## 3. The internal filesystem

If your devices has 1 Mbyte or more of storage then it will be set up (upon first boot) to contain a filesystem. This filesystem uses the FAT format and is stored in the flash after the MicroPython firmware.

### 3.1. Creating and reading files

To create a file try:

    >>> f = open('data.txt', 'w')
    >>> f.write('some data')
    9
    >>> f.close()

Then you can read back the contents of this new file using:

    >>> f = open('data.txt')
    >>> f.read()
    'some data'
    >>> f.close()

### 3.2. Listing file and more

The os module can be used for further control over the filesystem. First import the module:

    >>> import os

Then try listing the contents of the filesystem:

    >>> os.listdir()
    ['boot.py', 'port_config.py', 'data.txt']

You can make directories:

    >>> os.mkdir('dir')

And remove entries:

    >>> os.remove('data.txt')

### 3.3. Start up scripts

There are two files that are treated specially by the ESP8266 when it starts up: `boot.py` and main.py. The boot.py script is executed first (if it exists) and then once it completes the main.py script is executed. You can create these files yourself and populate them with the code that you want to run when the device starts up.

### 3.4. Accessing the filesystem via WebREPL

You can access the filesystem over WebREPL using the web client in a browser or via the command-line tool.

3.5. Accessing files with Ampy

Ampy (Adafruit MicroPython Tool) is an utility to interact with a MicroPython board over a serial connection.

Ampy is meant to be a simple command line tool to manipulate files and run code on a MicroPython board over its serial connection. With ampy you can send files from your computer to a MicroPython board's file system, download files from a board to your computer, and even send a Python script to a board to be executed.

pip3 install adafruit-ampy

Usage:

$ ampy --help

Usage: ampy [OPTIONS] COMMAND [ARGS]...

  ampy - Adafruit MicroPython Tool

  ….

Options:
  -p, --port PORT  Name of serial port for connected board. 
  -b, --baud BAUD  Baud rate. (default 115200)
  --help           Show this message and exit.

Commands:
  get  Retrieve a file from the board.
  ls   List contents of a directory on the board.
  put  Put a file on the board.
  rm   Remove a file from the board.
  run  Run a script and print its output.

List files on board

$ ampy -p /dev/ttyUSB0 ls
boot.py
Webrepl_cfg.py


4. Network basics

The network module is used to configure the WiFi connection. There are two WiFi interfaces, one for the station (when the ESP8266 connects to a router) and one for the access point (for other devices to connect to the ESP8266). Create instances of these objects using:

>>> import network
>>> sta_if = network.WLAN(network.STA_IF)
>>> ap_if = network.WLAN(network.AP_IF)

You can check if the interfaces are active by:

>>> sta_if.active()
False
>>> ap_if.active()
True

You can also check the network settings of the interface by:

>>> ap_if.ifconfig()
('192.168.4.1', '255.255.255.0', '192.168.4.1', '8.8.8.8')


4.1. Configuration of the WiFi

You can configure the module to connect to your own network using the STA_IF interface.

>>> import network
>>> sta_if = network.WLAN(network.STA_IF)
>>> sta_if.active(True)
>>> sta_if.connect('GLBTD-Guest', 'gl0b4nt4nd1l')
>>> sta_if.isconnected()
True
>>> print(sta_if.ifconfig())
('10.100.210.153', '255.255.255.0', '10.100.210.254', '8.8.8.8')

Here is a function you can run (or put in your boot.py file) to automatically connect to your WiFi network:

def do_connect():
    import network
    sta_if = network.WLAN(network.STA_IF)
    if not sta_if.isconnected():
        print('connecting to network...')
        sta_if.active(True)
        sta_if.connect('<essid>', '<password>')
        while not sta_if.isconnected():
            pass
    print('network config:', sta_if.ifconfig())

5. Network - TCP sockets

The building block of most of the internet is the TCP socket. These sockets provide a reliable stream of bytes between the connected network devices.

5.1. Star Wars Asciimation

The simplest thing to do is to download data from the internet. In this case we will use the Star Wars Asciimation service provided by the blinkenlights.nl website. It uses the telnet protocol on port 23 to stream data to anyone that connects. It’s very simple to use because it doesn’t require you to authenticate (give a username or password), you can just start downloading data straight away.

>>> import socket
>>> addr_info = socket.getaddrinfo("towel.blinkenlights.nl", 23)
>>> addr = addr_info[0][-1]
>>> s = socket.socket()
>>> s.connect(addr)

Now that we are connected we can download and display the data:

>>> while True:
...     data = s.recv(500)
...     print(str(data, 'utf8'), end='')
...

6. GPIO Pins

The way to connect your board to the external world, and control other components, is through the GPIO pins. Not all pins are available to use, in most cases only pins 0, 2, 4, 5, 12, 13, 14, 15, and 16 can be used.



The pins are available in the machine module, so make sure you import that first. Then you can create a pin using:

>>> from machine import Pin
>>> pin = Pin(14, Pin.OUT)

You can read the value on the pin using:

>>> pin.value()
0

Then set its value using:

>>> pin.value(0)
>>> pin.value(1)

Or:

>>> pin.low()
>>> pin.high()
