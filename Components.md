## Bluetooth

[Bluetooth RS232 HC-05](Bluetooth_RS232_HC05)

## Displays

### 16 x 2

Maybe your I2C address isn't 0x27. Click _here_ (TODO: write) to find your address.

[Library](https://github.com/fdebrabander/Arduino-LiquidCrystal-I2C-library)

``` cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
 
LiquidCrystal_I2C lcd(0x27, 16,2);
void setup()   
{
  Serial.begin(9600);  
  lcd.begin();   
  lcd.backlight(); 
  lcd.setCursor(0,0); 
  lcd.print("Hello, world!");
  delay(1000);
  lcd.setCursor(0,1);
  lcd.print("iaspp.com");
}
 
void loop() { }

```

### 64 x 48

[Display](Display64x48)

## LEDs

All values are for Vcc = +5V.

[Calculator](http://ledcalc.com/#)

### WHITE

Long leg to 270 ohms to source. Short leg to ground.

### RGB (TODO: Fix)

Red, common leg (long leg), blue, green.

For each leg: 270 ohms

[Example](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-arduino-lesson-3-rgb-leds.pdf)

#### Common Anode
Conect the long leg to +5V.

#### Common Cathode
Connect the long leg to ground.

### Ultra Violet

* Max. Forward voltage: 1.5V.
* Max. Forward current: 100mA.

## Resistors

### Usages

#### Pulldown

#### Pullup

### Types
#### Axial lead

##### How to read bands

###### 3 bands

###### 4 bands

###### 5 bands

#### Potentiometer

##### Rotational

![potentiometer](https://github.com/iagows/iagows.github.io/blob/master/img/wiki/PotentiometerRot.jpg)

##### Slide

## Sensors

### Light
