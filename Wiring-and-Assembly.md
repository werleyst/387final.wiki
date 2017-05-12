## Set up is simple and is mostly just connecting correct wires
1. Solder included pins to LCD Screen
2. Wire LCD RS pin to digital pin 12
3. Wire LCD Enable pin to digital pin 11
4. Wire LCD D4 pin to digital pin 5
5. Wire LCD D5 pin to digital pin 4
6. Wire LCD D6 pin to digital pin 3
7. Wire LCD D7 pin to digital pin 2
8. Wire 10k Ohm potentionmeter to +5V and GND with output to LCD VO pin
9. Wire 220 Ohm resistor to power screen (LCD pin 15 and 16)
10. Wire LCD VSS pin to GND
11. Wire LCD VDD pin to +5V
12. Wire GPS +5V pin to +5V
13. Wire GPS GND pin to GND
14. Wire GPS pin 10 to pin 10 (RX)
15. Wire GPS pin 9 to pin 9 (TX)
16. Connect 6 AA batteries in series to ground and power of wind sensor
17. Connect data wire of wind sensor to pin A1


## Here is a fritzing schematic of the setup.

![](https://raw.githubusercontent.com/werleyst/387midterm/master/images/gps.PNG)

(The GPS shield looks different than the schematic suggests but it only has 4 needed connections)

## Here is what the result looks like

![](https://raw.githubusercontent.com/werleyst/387midterm/master/images/20170316_213150.jpg)

[Pictures & Demos](https://github.com/werleyst/387final/wiki/Pictures-and-Demos)