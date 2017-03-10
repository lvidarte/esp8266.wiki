Over-The-Air (OTA) update is the wireless delivery of new firmware.

The ESP8266 has an amount of flash memory available to it. Let us divide that memory into two equal halves.
When an ESP8266 ships, your application will be loaded into the 1 st half of flash and will ignore the second half. From time to time, it will "call home" via the Internet and ask if there is a replacement set of firmware (a new version). If there is, then it will download that new firmware into the 2 nd half of flash. If that fully succeeds, the device will reboot and start running the new firmware from the 2 nd half of flash ... it will now ignore the 1 st half. A subsequent replacement of the firmware with yet another version will be loaded
into the 1 st half and the story repeats. Effectively, we are thus able to flip-flop between two versions.

A full OTA pipeline could be as following:

[[imgs/ota.png]]

Here we will focus on the last part, from the PHP script to the NodeMCU


Ref: [ESP8266: Continuous Delivery Pipeline – Push To Production](https://blog.squix.org/2016/06/esp8266-continuous-delivery-pipeline-push-to-production.html)