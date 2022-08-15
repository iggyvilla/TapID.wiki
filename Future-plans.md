Here are future plans (ones that I can think of) that people can work on eventually:
* Get an HTTPS certificate for the server to prevent packet sniffing (look up Wireshark to see how packet sniffing is done)
* Perform a physical deployment of the system and the server to test its effectiveness
* Find a cheaper local PCB manufacturer (JLCPCB is based in China, $2 for production, $14 for shipping). Either that or buy the boards in bulk to reduce shipping costs.
* Instead of using the ESP-01, make the Pi Pico communicate with an [ESP8266 dev board](https://www.lazada.com.ph/products/allan-nodemcu-wireless-module-ch340-v3-lua-wifi-expansion-esp8260-wifi-internet-of-things-development-board-based-esp8266-esp-12e-arduino-iot-wifi-module-ch340-i2365352661-s10950748739.html?spm=a2o4l.searchlist.list.2.3f6456cdZXlOcn&search=1) via UART to have faster response times (in theory it should have, I'm not entirely sure, test it!) and better and more updated libraries.
  * This one's a follow-up to the previous one, but re-write the entire ground module software in C++. It should (hypothetically) increase response times.
  * If you can, re-write the entire ground module in Arduino's C++. Only problem I see with this is the lack of ports and that you'll have to design your own PCB.
* Run the server on Linux (preferably Ubuntu Server if you're familiar with bash)
  * Bonus extra feature - put the `/tapapi/01-tapapi` shell file in the `/etc/update-motd.d/` and mark it as executable (`chmod +x`) to have a fancy logo open up on SSH connect!
* Set the `TAPID_JWT_PASSWORD` env variable to its corresponding value (this is the "pass" keyword in the JWT).
* Use the second revision PCB (first rev had wrong connector pitches)
* Research the security of TapID's RSA implementation (where e=65537, key_size=2048)
* Re-write the RFID's trailer sectors (where `z % 4 == 3`) to change the authentication keys.
* Always use template strings (`%s`) in SQL queries to prevent SQL injection attacks
* Add a "heartbeat" feature to the ground module to ensure that they have a reliable connection to the API.
* Remove the `debug=True` in the server's `app.run` to set it to deployment mode.