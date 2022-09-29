Welcome to the Newtron build-guide!

# Parts list

First up, heres all the parts you'll need:

- [Teensy 4.1](https://www.conrad.de/de/p/pjrc-mikrocontroller-teensy-4-1-2269230.html)
- [16x2 I2C-LCD Display](https://www.conrad.de/de/p/joy-it-sbc-lcd16x2-display-modul-6-6-cm-2-6-zoll-16-x-2-pixel-passend-fuer-entwicklungskits-raspberry-pi-arduino-b-1503825.html)
- [Through-hole USB female connector](https://de.rs-online.com/web/p/usb-steckverbinder/6741325)
- [3.5mm socket](https://de.rs-online.com/web/p/klinken-steckerbuchsen/5051429)
- generic push button
- JST-XH Connectors
- [3D Printed parts](CAD/3MF/)
- M4x20 Screws


# Electronics

Now let's go over all the connector cables you'll need to make.
Refer to the [Schematic](CAD/Newtron_Schematic.pdf) for detailed wiring.

USB Port: (You may want to bend in the 2 little silver feet on the USB Plug)

<img src="https://user-images.githubusercontent.com/78741736/182795334-7a1e6e6e-6357-480d-b735-0dfa330438a1.JPG" alt="" width="600"/>

Pedal jack:

<img src="https://user-images.githubusercontent.com/78741736/182795389-f8a6395b-4bba-4732-a6f8-5188ec67dc37.JPG" alt="" width="600"/>

Button:

<img src="https://user-images.githubusercontent.com/78741736/182795409-15501130-b6f0-4c5a-8f1e-994f052e65b4.JPG" alt="" width="600"/>

Display cables:

<img src="https://user-images.githubusercontent.com/78741736/182795470-eda12e60-476b-4890-826c-eccdea96f23d.JPG" alt="" width="600"/>


Then You'll need to solder some JST-XH female connectors to the Teensy like this:

<img src="https://user-images.githubusercontent.com/78741736/182794769-4b2c661b-feb1-41eb-9864-1852cbda7a34.JPG" alt="" width="600"/>

On the Display-Module, bend the 4 connector pins upwards so that they are staight and not angeled 90°. I decided to solder on some straight pins.

<img src="https://user-images.githubusercontent.com/78741736/190451793-f370c7da-8ec4-4c55-83c6-2cb73d2fe4a3.JPG" alt="Display" width="600"/>




# Software

## Arduino

At first i was using one of these little [USB Host Boards](https://www.hobbytronics.co.uk/usb-host/usb-host-board-v24), sold by HobbyTronics and an Arduino Leonardo.
These Host boards can, among many other cool things, take data from a USBSerial connection, and "convert" it to standard RX / TX signals.
After that, reading the Serial Port using the Arduino would be very simple.
All that code is still present.
(files labeled with "Leonardo")


## Teensy

Then i figured out that all this would be much simpler using a Teensy 4.1, as it has a USB Host built in.
It's essentially the same, only with some extra USB code that i ripped from [here](https://github.com/PaulStoffregen/USBHost_t36/blob/master/examples/Serial/Serial.ino).
(files labeled with "Teensy")

## Aduino IDE

If you came this far, you should already be familiar with some Arduino programming.

in short: just flash the [Teeny_Newtron_with_LCD](https://github.com/FabianMPunkt/Newtron/blob/main/Arduino/Teensy_Newtron_with_LCD/Teensy_Newtron_with_LCD.ino) file

For Arduino IDE 1.8 (legacy), you will need the [Teensyduino](https://www.pjrc.com/teensy/teensyduino.html) addon.
In Arduino IDE 2.0.0 and newer, you can simply add the Teensy Board via the in-built board-manager.

Libraries needed:
- LCD_I2C.h
- Keyboard.h
- USBHost_t36.h

Teensy settings:
- CPU Speed: 396MHz
- USB Type: "Serial + Keyboard + Mouse + Joystick"


# Case & Assembly

First you'll need to print all the [3D Printed parts](CAD/3MF/).

The Display-Module can be simply pushed into the front panel.

Place the button in the little slot and screw on the 3.5mm jack like shown:

<img src="https://user-images.githubusercontent.com/78741736/190461803-36ffaa26-fc16-4708-850e-d30724f0bfab.JPG" alt="" width="650"/>

Then, slide in the Teensy and place the foot in the bottom slot.

<img src="https://user-images.githubusercontent.com/78741736/190622855-94a4eced-1e6a-4896-91a4-cec08eff5c9e.JPG" alt="" width="650"/>

Connect everything like shown here or use the schematic for more detail.

<img src="https://user-images.githubusercontent.com/78741736/190622869-243038ef-0313-4509-baad-4b7da86af083.JPG" alt="" width="650"/>

I used some threaded inserts on the top to hold everything together.

<img src="https://user-images.githubusercontent.com/78741736/190622871-4818b015-2966-46a9-86a1-d6a6110520af.JPG" alt="" width="650"/>
