## MicroPython Code
You can use the `template_main.py` in the `ground_module_python` directory and go to line 222.

```py
payload = {
                "jwt": "".join(jwt_buf),
                "uid": formatted_uid(uid),
                "event_name": "example_event",
                "event_data": {
                    "hello": "world",
                    "test": "data"
                }
            }
```

Here you can freely edit the `event_name` and `event_data` keys to request the event_name of your plugin and the data your plugin requires. For context, this is the payload that will be sent in the POST request.

Then in line 245, you can edit the code within the if statement to do anything you want. This code gets ran when the user is successfully authenticated.
```py
# If everything went well (200 OK)
if resp.response_code == 200:
    # Do anything you want in here
    pass
```

I recommend reading through the code, seeing exactly what each statement does, and that will give you a deeper understanding of what is happening.

## Wiring 
<p align="center">
<img src="https://cdn.discordapp.com/attachments/923273861133377556/948470920807317514/Schematic_TapID_Ground_Module_2022-03-02.png"> 
</p>

Basically, the blue triangle things with the same labels are connected. It's done like that to increase readability. The JST connectors are just connectors to easily disconnect the parts in case of a fault. If it says MFRC522_SCK goes into GP2, then just connect the MFRC522 modules SCK pin to GP2. GND pins always connect to ground, 5V pins always connect to 5V (called VBUS on the Pi Pico).

But because I love you, person reading this, here is an easier-to-read table of everything:
| Module | Pin | Pin on Pico |
| --- | --- | --- |
| MFRC522 | SDA | GP1 |
| | RST | GP0 |
| | SCK | GP2 |
| | MOSI | GP3 |
| | MISO | GP4 |
| I2C LCD | SDA | GP6 |
| | SCL | GP7
| ESP-01 | RX | GP12 |
| | TX | GP13 |
| | EN | 3V3(OUT) |
