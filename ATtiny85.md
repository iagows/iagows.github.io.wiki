## Appearance

![ATtiny85](https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Attiny85_ci.jpg)

## Pins

![ATtiny85 Pins](https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Attiny85_pins.jpg)

## Programming

### Using Arduino Uno as ISP

![Arduino Uno as ISP](https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Attiny85_prog.png)

#### Parts

* Arduino Uno
* Breadboard
* 10uF electrolytic capacitor
* Wires
* ATtiny85

#### Conections
* Arduino +5V > ATtiny Pin 8
* Arduino Ground > ATtiny Pin 4
* Arduino Pin 10 > ATtiny Pin 1
* Arduino Pin 11 > ATtiny Pin 5
* Arduino Pin 12 > ATtiny Pin 6
* Arduino Pin 13 > ATtiny Pin 7
* Capacitor
    * Ground to arduino ground
    * Positive to arduino reset

If you have any problems, try removing the capacitor

#### Setting the Arduino

* File > Examples > ArduinoISP
* Upload

Arduino IDE doesn't support ATtiny by default. Let's add:

* File > Preferences > Additional Boards Manager URLs
* Add: https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json
* Tools > Board > Board Manager
* Find: attiny by Davis A. Mellis

Now Arduino IDE support ATtiny.

#### Uploading
* Tools > Board > ATtiny
* Tools > Processor > ATtiny85
* Tools > Clock > 1 MHz (internal) or 8 MHz (internal)
    * If 8 MHz (internal) [only first time]
        * Tools > Burn bootloader
* Tools > Programmer > Arduino as ISP

Done.