# Sigil flasher

Open https://cvlt-of-baph0mau5.github.io/sigil-flasher/ in Chrome, Edge, Brave or Opera on a computer.

It flashes sigil-sense, passive wardriving firmware for ESP32, ESP32-S3 and ESP32-C5 boards. Plug
the board in, press Connect, check the board it detected, confirm, and flash. You can back up the
firmware already on the board to your computer first.

Firmware: `fw-20261123-0957-8e848f1`. This repo holds only the flasher page and the built images, copied here from
the private firmware repo with each release. Flashing uses
[esptool-js](https://github.com/espressif/esptool-js) (Apache-2.0).
