## Appearance

![Atmega328P-PU](https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Atmega328p-pu-ci.png)

## Pins

![Atmega328P-PU pins](https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Atmega328p-pu-pins.jpg)

## Programming

![Arduino as ISP](https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Atmega328p_prog.png)

### Using Arduino Uno as ISP

#### Parts
* Arduino Uno
* Breadboard
* 4.7uF electrolytic capacitor
* Wires
* Atmega328p

If you have any problems, try using a 4.7uF capacitor from reset to ground

#### Setting the Arduino
* File > Examples > ArduinoISP
* Upload

Arduino IDE doesn't support Atmega328p without crystal

* Download [this](https://github.com/technoblogy/atmegabreadboard)
* extract to your projects directory/hardware
* restart arduino IDE
* Tools > Board > Atmega328 under breadboard

[Source](http://www.technoblogy.com/show?1YO1)

#### Uploading
* Tools > Board > Atmega328 under breadboard
* Tools > Clock > 1 MHz (internal) or 8 MHz (internal)
    * If 8 MHz (internal) [only first time]
        * Tools > Burn bootloader
* Tools > Programmer > Arduino as ISP

Done.