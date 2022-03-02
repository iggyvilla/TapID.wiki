## So... how do we actually deploy this thing in real life?
You'll need a few things: 
1. A fully-assembled Ground Module
2. A server computer for the API (preferably Linux on a Raspberry Pi so it uses the least amount of system resources and power)
3. A Wi-Fi connection

The Wi-Fi connection doesn't have to be stable. We only have to worry about the local area network (LAN), as we're only connecting to the server located within the network itself. 

In an ideal world, the school should have a second Wi-Fi network with routers all around the campus just for the server itself to prevent [packet sniffing](https://www.netscout.com/what-is/sniffer) and student interference, such as when it is peak time for internet usage.

### Running the server
Install Python 3.9.x, go download the repository, open the shell and `cd` into the `tapapi` directory, and then run the following commands in order:
```
pip3 install pipenv

pipenv shell

pipenv install

python3.9 main.py
```

If you want to use [SSH](https://www.ucl.ac.uk/isd/what-ssh-and-how-do-i-use-it), you can install `tmux` so the server can run in the background (`screen` works too, but I'm more familiar with `tmux`).

```sh
# Make a new tmux session named "tapapi"
tmux new -s tapapi

# Connect to the session 
tmux a -t tapapi
```
To exit a session you can do `Ctrl+B D`

Optionally, you can edit the SSH motd to add the TapAPI logo on connection (just move the 01-tapapi file to the SSH motd directory and mark it as an executable by doing `chmod +x 01-tapapi`). Just an aesthetic thing.
<p align="center">
<img width="700" src="https://cdn.discordapp.com/attachments/923273861133377556/948557322823819334/unknown.png">
</p>

Next, modify the Ground Module code to point to the server ip and port (port you can specify in the server's main.py file, the IP you'll have to find through other ways ask Google)
```py
# Find these variables and change them
SERVER_IP = "127.0.0.1"
SERVER_PORT = 8000
```

Lastly, make sure to set the `TAPID_JWT_PASSWORD` environment variable to the `"pass"` key encoded inside the JWT.