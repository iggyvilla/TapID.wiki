## Making a plug-in
##### I will preface this by saying that I assume you already know some Python and API networking before reading this page. If you don't, there are a lot of good tutorials on YouTube, and I linked a few channels I like in the ["Before you start..."](https://github.com/iggyvilla/TapID/wiki/Before-you-start...#where-can-i-learn-all-these-things) section.

There is an example plug-in in the main branch of the repo in `tapapi/plugins/example`. Let's check it out here and go through it line by line:
```python
from utils.responses import PluginResponse
from utils.parse_payload import TapAPIRequestPayload

event_name = "example_event"


def run(jwt_decoded: dict, payload_data: TapAPIRequestPayload, args, conn) -> PluginResponse:
    return PluginResponse(response_code=200, payload={"hello": "world", "echo": payload_data.event_data, "jwt_decoded": jwt_decoded})
```
The plug-in basically echoes back the `event_data` sent to it and the decoded JWT. **ONLY USE THIS FOR TESTING.**

## Basic setup

First, we import a PluginResponse. It's a simple class that encapsulates information that TapAPI will need to return to the Ground Module.
### Importing
```python
from utils.responses import PluginResponse
from utils.parse_payload import TapAPIRequestPayload
```
**EVERY plug-in has to return a `PluginResponse`** for the sake of safety and reliability. We don't want any plug-in to return anything other than a simple HTTP response code and a JSON payload to the Ground Module. If you return anything other than a `PluginResponse`, the server will refuse to return any information aside from a `501` error response code. `TapAPIRequestPayload` is being imported just for type hinting. It's optional.

### Event name
We then define a variable named event_name and assign it a string
```python
event_name = "example_event"
```
This is where you define the name that your plug-in will respond to. When a Ground Module requests an event, it should request for your plug-in using its event name. 

_ex._ 
When a Ground Module requests with this payload:
```json
{
  "jwt": "...",
  "uid": "4B 3D 29 1C",
  "event_name": "canteen_purchase",
  "event_data": {
    "subtract_amount": 50
  }
}
```

A plug-in where its `event_name = "canteen_purchase"` will be ran.

### run() function
The star of the show, the run function, has to be defined and has to be a function named `run`.
```py
def run(jwt_decoded: dict, payload_data: TapAPIRequestPayload, args, conn) -> PluginResponse:
```
The `: dict`, `: TapAPIRequestPayload`, and `-> PluginResponse` parts are not needed (they are called type hints, see [this Real Python article](https://realpython.com/lessons/type-hinting/)), but are recommended because type hints give an IDE's IntelliSense feature an idea of what data type you're working with, meaning you'll have an easier time coding because you get pop-ups of a types properties/methods. The `jwt_decoded` and `event_data` come from the Ground Module request itself, and you can use this data for your plug-ins needs.

What exactly is being passed in? Below is a table of the different methods per argument and the valuable data it holds:
##### Properties in brackets (`[]`) are keys in a `dict`, not a class property.
| Argument | Property | Use |
| --- | --- | --- |
| `jwt_decoded` | `["name"]` | The student's full name (ex. Enrique Miguel Jose E. Villa) |
|  | `["grade"]` | The student's grade |
|  | `["uuid"]` | The student's unique ID (could be useful for identifying without holding names which could be potentially sensitive info)|
| `payload_data` | `jwt` | The raw private-key encrypted JWT |
|  | `uid` | The student's RFID card UID |
|  | `event_data` | The `event_data` dict passed along in the request |
| `args` | All `argparse` args | Args object holding settings when running the server (see `utils/configure_argparse.py`, its what it returns) |   
| `conn` | `psycopg2` connection object properties | So you can initialize a connection to the database within your plug-in |

Then anything you want can happen within the function, as long as it returns an instance of the PluginResponse class. This class has to be initialized with an [HTTP response code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) representative of what your plug-in just did and can optionally contain data to return to the Ground Module (which the Ground Module can receive do anything with). In this example plug-in case, we simply "echo" back the data sent to it and the decoded JWT. 

```py
    return PluginResponse(response_code=200, payload={"hello": "world", "echo": payload_data.event_data, "jwt_decoded": jwt_decoded})
```
And that's it! Congratulations on your first plug-in. Just put the plug-in inside the `/plugins` directory of wherever the server is being run on and restart the server (which means you preferably add a plug-in when the system is not being used at all). 

## Testing on a local machine
If you need to test if it just runs without the real server, then you can just download the repo, and run the server on your own machine, although you'll have to do a few things first. 
1. Install PostgreSQL and run `/extras/make_databases.py`.
2. Run the server by first `cd`-ing to its directory in the terminal and running `pip install pipenv`, `pipenv shell`, then `pipenv install` 
2. Run `/extras/home_testing.py`. Answer the questions there it should give you a JSON payload in the terminal. Copy it and store it somewhere.
3. Post a `PUT` request to `http://localhost:5000/event` with the payload given by `home_testing.py` (you can use Python's [requests module](https://realpython.com/python-requests/)).

```
Enter your database username:
<enter username>
Enter your database password:
<enter password>
Enter your plug-ins event_name:
<enter event name>
Enter the password required to verify your JWT:
<enter password for JWT verification>
Creating public-private key pair...
Inserting public key into database and private key in test database...

Payload to send to the server:
{'event_name': 'event', 'jwt': 'eyJ0eXA ... kIQ', 'event_data': {'test': 'test'}}
```
_What home_testing.py looks like_

`home_testing.py` basically adds a dummy entry in the TapID database for the card UID `00 00 00 00` and makes a JWT that decodes for that UID. **It will error if you run it for the second time. It's not a bug, it's a feature!**