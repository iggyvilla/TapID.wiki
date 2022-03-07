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

It's going to ask for you to sign in using your Google account. This is for the google sheet that stores live book borrows. If the library sheet you want to use is private, use an account that has access to the sheets. 
```
Please visit this URL to authorize this application: https://accounts.google.com/o/oauth2/auth...
```
<p align="center">
<img src="https://cdn.discordapp.com/attachments/923273861133377556/950357927506628668/unknown.png" width=250px/>
</p>

If you want to use [SSH](https://www.ucl.ac.uk/isd/what-ssh-and-how-do-i-use-it), you can install `tmux` so the server can run in the background and won't close once you exit the SSH session (`screen` works too, but I'm more familiar with `tmux`).

```sh
# Make a new tmux session named "tapapi"
tmux new -s tapapi

# Connect to the session 
tmux a -t tapapi
```
To exit a session you can do `Ctrl+b D`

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

Lastly, make sure to set the `TAPID_JWT_PASSWORD` environment variable to the `"pass"` key encoded inside the JWT and set the `GAPIKEY` environment variable to your Google API key (see [this](https://developers.google.com/workspace/guides/create-project), and [this](https://developers.google.com/workspace/guides/enable-apis)).

## Networking
You can make the Ground Modules connect to the same network as the student Wi-Fi network, but if possible, create a separate network just for TapID requests. When you have to use the same network, make sure to give the server an HTTPS certificate to prevent packet sniffing.

It does not need a fast connection (or a connection at all, depending on the usage) to the outside world, it simply needs multiple routers connected to each other. TapAPI only needs a local area connection. **Make sure that the TapAPI IP is assigned a static IP. Check your router settings.**

### What if I want the websites to have nice URLs, like library.tapid.edu?
You can go Google how to make your own local DNS server. The URL will only work if you're connected to the same Wi-Fi as the server. Here's a cool guide to possibly get you on the right track: https://stevessmarthomeguide.com/home-network-dns-dnsmasq/

If you want the website to work outside school, the local DNS will not work (you will have to buy one from a DNS provider), and for the website to be reachable, do some research on port forwarding. If somehow it doesn't work, try and look around port forwarding services in the Philippines. From experience, most ISPs in the Philippines don't offer port forwarding to non-business Wi-Fis, so if that does happen on your campus network, you can check out [remote.it](https://remote.it), [ngrok](https://ngrok.com), or [playit.gg](https://playit.gg).


## JWT creation

JWTs are made by using Python [cryptography library](https://pypi.org/project/cryptography/). The code below is code permutated from `utils/authentication.py`. Each card should have a new private_key, so when generating JWTs put it in the `for` loop.
```py
import jwt
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization

# 65537 as a public exponent is standard (e=3 is used sometimes, but a
#  student can do future research on the security of this RSA implementation)
private_key = rsa.generate_private_key(
    public_exponent=65537,
    key_size=2048
)

# What's all this PEM, PKCS8, PKCS1 stuff?
# Read: https://stackoverflow.com/questions/48958304/pkcs1-and-pkcs8-format-for-rsa-private-key
encrypted_pem_private_key = private_key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.NoEncryption()
)

encrypted_pem_public_key = private_key.public_key().public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.PKCS1
)

# The private keys come in a byte-encoded format, so we turn it into a string by using .decode('utf-8')
# Use these encoded keys to make it possible to save it in a database  
# utf8_pem_private_key = encrypted_pem_private_key.decode('utf-8')
utf8_pem_public_key = encrypted_pem_public_key.decode('utf-8')

encoded = jwt.encode(
    {"name": "Enrique Miguel Jose E. Villa", "grade": 12, "pass": "Hedcen92"}, 
    encrypted_pem_private_key, 
    algorithm="RS256"
)
```

The `encoded` variable can then be put into the card using the Ground Module's WRITE mode. I'll leave it to you to modify the code to be able to write JWTs one by one to save time. You can do it! Here's how I would approach it:
1) Use the `ujson` library to read a JSON file with an array filled with JWTs
2) Put the write code under a for loop 

## Troubleshooting
If you see the following error:
```
psycopg2.OperationalError: connection to server at "localhost" (::1), port 5432 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?
connection to server at "localhost" (127.0.0.1), port 5432 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?
```
There is something wrong with your PostgreSQL installation. Is the server on? Can you access it through the command line? Did you run the server using the right `user` and `pass` args?