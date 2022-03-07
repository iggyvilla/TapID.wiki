The Ground Module is based on the Raspberry Pi Pico and MicroPython 3.9. WiFi functionality was added via an ESP-01 and RFID via the MFRC522.
I bought all of them through [Lazada](https://lazada.com.ph).


## Sources
Big thanks to the following libraries:
1. `danjperron/micropython-mfrc522`
2. `dhylands/python_lcd`

## Setup
MicroPython works by running the `main.py` present in its root file directory. Transferring the main.py file there is a task you'll have to research yourself because it's different for every workflow. There are some good "quick setup" tutorials on YouTube, which I'm sure you can search for yourself. The setup below is only applicable to PyCharm users.

### PyCharm MicroPython setup
For workflows like mine using the PyCharm IDE, just install the [PyCharm MicroPython plugin](https://plugins.jetbrains.com/plugin/9777-micropython) and go to `Tools > Micropython > REPL` to open the Raspberry Pi Pico's Python terminal. If you want to transfer this repositories `/ground_module_python` directory, edit your configuration to flash the entire directory instead of the single `main.py` file (see images below). 

<p align="center">
  <img width="410" src="https://cdn.discordapp.com/attachments/923273861133377556/948141718350462986/unknown.png">
</p>

<p align="center">
  <img width="460" src="https://cdn.discordapp.com/attachments/923273861133377556/948141827897298944/Screen_Shot_2022-03-01_at_4.57.02_PM.png">
</p>

Now just do `CTRL+R` to run `Flash ground_module_python` and it will flash (transfer) the entire directory to the Pi Pico instead of a single file.

## Types of Ground Modules 
There are three ground module files, each for different ground module uses and each requires less/more components:
| Python file | Components needed | Use |
| --- | --- | --- |
| `canteen_main.py` | Pi Pico, Keypad, ESP-01, MFRC522, LCD | For handling any kind of chit transaction |
| `library_main.py` | Pi Pico, MFRC522, ESP-01, LCD | For handling the library borrowing |
| `attendance_main.py` | Pi Pico, MFRC522, ESP-01, LCD | Handles the attendance logging through RFID cards |
| `template_main.py` | Pi Pico, MFRC522, ESP-01, LCD | An empty template where all the required code is already written, you can expand on it. |

Just rename the one you want to flash to the main directory to `main.py`.