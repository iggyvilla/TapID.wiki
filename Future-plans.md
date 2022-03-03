Here are future plans (ones that I can think of) that people can work on eventually:
* Get an HTTPS certificate for the server to prevent packet sniffing (check Wireshark)
* Perform a physical deployment of the system and the server to test its effectiveness
* Find a cheaper local PCB manufacturer (JLCPCB is based in China, $2 for production, $14 for shipping)
* Instead of using the ESP-01, make the Pi Pico communicate with an [ESP8266 dev board](https://www.lazada.com.ph/products/allan-nodemcu-wireless-module-ch340-v3-lua-wifi-expansion-esp8260-wifi-internet-of-things-development-board-based-esp8266-esp-12e-arduino-iot-wifi-module-ch340-i2365352661-s10950748739.html?spm=a2o4l.searchlist.list.2.3f6456cdZXlOcn&search=1) via UART to have faster response times (in theory it should have, I'm not entirely sure, test it!) and better and more updated libraries.
