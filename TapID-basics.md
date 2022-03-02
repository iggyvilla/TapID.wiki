## What is TapID and its ecosystem?
I find that the best way to think of TapID is as a way of "virtually signing" things to make sure it's actually you. The way we "sign" things is with public-private key cryptography (A.K.A. [asymmetric cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography)). This all came from the idea of paying with RFID cards in the canteen instead of those pesky chits. I first had to address the question: "How do we make sure it's actually the person buying? And how do we keep this information secure and safe?". Once I had that down, the system's potential started to show.

![The very first TapID prototype](https://cdn.discordapp.com/attachments/878539043372171284/940532362666725426/D9D1DFC2-8952-47D0-9F2D-064E63EA92CE.jpg)
_The very first TapID prototype made by my Grade 10 expo team (Austria, Cabrera, Tolentino, Villa; sorry about the messy lab)_

![The insides of the very first TapID prototype](https://media.discordapp.net/attachments/878539043372171284/940532437916725318/C5D48764-26E3-4A52-961A-997B7656471A.jpg?width=1280&height=720)
_Inside the very first TapID prototype. It was powered by the Arduino Mega (I eventually learned that we didn't need this much power OR ports. P.S. learn how to use a protoboard or organize wiring if you use Dupont/jumper wires like this hideous beast)_

If we can verify that it's actually the person putting their card down on a sensor, then we can do a lot with that "verified" status. We can use that to perhaps automate borrowing library books, opening doors, tracking in/out times, etc. There's a lot you can do with it, and I'm sure you can think of something cool and useful to use on.

The reason I like to call it a "Tap" ecosystem is because of its modularity. Since its open-sourced and you can see the code for yourself, you can easily add your own [plug-ins](https://github.com/iggyvilla/TapID/wiki/TapID-basics#plug-ins) and functionality in the server or make your own Ground Modules that talk with the server itself. 

## Events/Plug-ins
Plug-ins are basically the different things you can do with TapID, and the reason that TapID is unique. When we verify a persons identity, a plug-in kicks in and does whatever it was coded to do. In the code, plug-ins are named "events", because they are triggered when an event is happening (buying chits? borrowing books? it can be anything as long as there is a [Ground Module](https://github.com/iggyvilla/TapID/wiki/TapID-basics#ground-module) for it)

Confusing? For example, someone wants to buy food in the canteen. The person then puts down his/her card on the sensor, we verify that it's them, then the server goes: "What do we do when someone wants to buy chits?". That's when the plug-in assigned for buying chits runs (you can code it to do anything, which is the magic of the system)! In this case, we have to check how much money they have currently, and subtract the money they spent on chits from it. That subtracting and balance checking is what the plug-in does. It can do anything you wish, as long as it answers to the server's call when your plug-in is being called.

## TapAPI
This is where all the processing happens. You can think of a server as something that answers orders from other little computers. 
Maybe you've heard of Minecraft servers, and that's exactly what it does when you connect to one. Your game asks for the location of other players, and the server _serves_ the data to you. We talk to the server via HTTP, a protocol that you use every single day to grab websites or update websites (watching YouTube videos, chatting with friends, etc.). It's basically WiFi, and when we want to talk to the server, we "request" things from it.

In TapID's case, we check if a person actually is the person they say they are (and didn't just spoof a card), then the server asks your plug-in to do what it does. If your plug-in errors anywhere or if it successfully does what it's supposed to do, then the server will relay that to the [Ground Module]((https://github.com/iggyvilla/TapID/wiki/TapID-basics#ground-module)).

## Ground Module
The Ground Module is how we physically interface with the server. It's where the user actually taps their card on to prove it's them. To be clear, all the verifying is done on the [server](https://github.com/iggyvilla/TapID/wiki/TapID-basics#plug-ins), the most basic Ground Module's job is to _just relay the information_ in the card to the server, then see if the server does what you ask it to do. This ground module can do anything after authentication (within the realm of physics, electronics, and your budget, of course). Seriously. Want to make a stove that only works if it's you? It's possible! (so yes Sir Romar, it _can_ cook _Adobo_). As long as it talks with the server via Wi-Fi, then it's a Ground Module.

For example, you can add a keypad (like I did) so the canteen staff can enter how much money you spent on cheese sticks or maybe add a screen to show how late you are to class. The possibilities are endless, as long as you can think of them.

## Communication hierarchy 
All-in-all, when someone taps a card, this is everything the system does, un-jargonized for the newbies:
_(For the sake of this example, let's pretend someone orders chits)_
1. Ground Module detects a card that stores a persons information in a "locked box" and tries to read the information 
2. Ground Module sends that "locked box" to the server 
3. Server checks if they can "open" the "locked box" with the key assigned to the person (if it doesn't open then someone is up to no good)
4. If they can, they ask "Hey, this guy wants to order chits, what do we do?" 
5. That plugin answers, does it's job, and tells the server if everything went well 
6. If everything went well, the Ground Module will say everything went a-okay to the user, else tell them something went wrong.

![Diagram of the entire system](https://cdn.discordapp.com/attachments/878539043372171284/940546031916023848/unknown.png)
_A diagram of the entire system_

***

Okay, I'll convert that to the nerd-word version. If you understand it, then congratulations! You understand TapID at its very core. If you don't then research the words you don't understand one by one until you can get it. Or ask a question in the repo's [issues section](https://github.com/iggyvilla/TapID/issues). Or just don't understand it. You don't have to understand it low-level _(that's the magic of Computer Science...)_.

1. Ground Module detects an RFID card on its sensor with a JWT stored in it's 0th-63rd sectors (minus trailer blocks) and tries authentication with a key consisting of 6 bytes 
2. `POST` requests a (correctly formatted) JSON payload via HTTP (preferably HTTPS, see future plans page) to the TapAPI REST API with the user's private-key encrypted JWT
3. Server tries to decrypt the JWT with the public key associated with the RFID card's 8-bit UID
4. If there's a decryption error it's either (1) a corrupted card or (2) a student up to no good
5. Check the JWT's `"pass"` key and if it matches your required password. If it's not, a student is up to no good (again)
4. Use Python's `importlib` to dynamically import the plug-in's `run()` function and run it
5. If it throws an exception, return an internal server error response (`500 INTERNAL SERVER ERROR`). If it doesn't, return a `200 OK` response 
6. If everything went well, the Ground Module **should** say everything went a-okay to the user through any means
