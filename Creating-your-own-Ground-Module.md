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

## Wiring 
<img> 