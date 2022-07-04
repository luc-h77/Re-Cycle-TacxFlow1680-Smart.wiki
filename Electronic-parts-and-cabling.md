Welcome to the Re-Cycle-TacxFlow1680-Smart wiki!

Ride your Tacx Flow 1680 as a smart trainer. It's simple to convert and parts will only cost you $20-$30 AUD. If you're experienced in electronics you'll get it up and running in an hour. If you're a starter follow my instructions, I'm trying to explain it as simple as possible.

You need these parts:

* 1 ESP 32 WROOM or WROVER module (WROOM is sufficient): https://www.ebay.com.au/itm/202939714344
* 1 SN74LS14 Hex Schmitt Trigger: https://www.jaycar.com.au/74ls14-hex-schmitt-trigger-ic/p/ZS5014
* 1 Diode 1N4001: https://www.ebay.com.au/itm/324232568897?var=513301644952
* 1 Resistor 1.1K: https://www.jaycar.com.au/1-1k-ohm-0-5-watt-metal-film-resistors-pack-of-8/p/RR0573
* 1 Resistor 150: https://www.jaycar.com.au/150-ohm-0-5-watt-metal-film-resistors-pack-of-8/p/RR0552
* 2 Resistors 220: https://www.jaycar.com.au/220-ohm-1-watt-carbon-film-resistors-pack-of-2/p/RR2558
* 1 RJ12 6P6C Socket: https://www.aliexpress.com/item/32872180776.html or https://www.jaycar.com.au/rj12-socket-6p6c-keystone-jack-white/p/YN8027
* 1 Red LED: https://www.jaycar.com.au/red-5mm-led-8mcd-round-diffused/p/ZD0150
* 1 Green LED: https://www.jaycar.com.au/green-5mm-led-80mcd-round-diffused/p/ZD0170
* Some jumper wires
* Breadboard or Soldering Board
* TACX FLOW 1680 Trainer (the orange one)

![All Parts except the trainer](https://github.com/luc-h77/Re-Cycle-TacxFlow1680-Smart/blob/main/Parts.jpg?raw=true)

![Connect the Breadboard](https://github.com/luc-h77/Re-Cycle-TacxFlow1680-Smart/blob/main/Breadboard.jpg?raw=true)

![Tacx Flow 1680](https://github.com/luc-h77/Re-Cycle-TacxFlow1680-Smart/blob/main/TacxFlow1680.PNG?raw=true)

Now connect the jumper wires on the breadboard and connect the ESP32 and RJ12 socket as outlined here (pic below): https://easyeda.com/editor?from=oshwlab#id=2c62fa25592e45c08508c0894b94b02e
![Cabling](https://github.com/luc-h77/Re-Cycle-TacxFlow1680-Smart/blob/main/Cabling.PNG?raw=true)

The 1N4001 Diode has a direction, make sure to insert it correctly.

A version soldered onto a breadboard, led's and button still to be added.

![Soldered on breadboard](https://github.com/luc-h77/Re-Cycle-TacxFlow1680-Smart/blob/main/ESP%20Soldered.JPG)

Last step -  upload the code in the Arduino IDE to your ESP32 module.