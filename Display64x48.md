## About

<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/64x48a.jpg" alt="Display 64 x 48" width="200"></img>
<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/64x48b.jpg" alt="Display 64 x 48" width="200"></img>

* Screen Size: 64×48 pixels (0.66” Across)
* Operating Voltage: 3.3V
* Driver IC: SSD1306
* Interface: IIC(I2C)
    * IIC Address: 0x3C or 0x3D

## Pins

| Shield | Arduino |
|--------|---------|
| 3.3v   | 3.3v    |
| gnd    | gnd     |
| D1     | SCL     |
| D2     | SDA     |
| RST    | 2       |

## Source

### display.h

``` cpp
#ifndef DISPLAY_H
#define DISPLAY_H
 
#include <SPI.h>
#include <Wire.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_GFX.h>
 
class Display
{
  public:
    Display();
    ~Display();
    void setup(int resetPin, bool showIntro = false);
    void clearDisplay();
    void draw(int x, int y);
    void show();
    void prepareText();
    void print(String &s);
    void println(String &s);
 
  private:
    Adafruit_SSD1306 *display;
};
 
#endif // DISPLAY_H
```

### display.cpp

``` cpp
#include "display.h"
 
// SCL GPIO5
// SDA GPIO4
 
#ifdef FLIP
  #define XX 0
  #define YY 0
#else
  #define XX 32
  #define YY 8
#endif
 
Display::Display() {
 
}
 
Display::~Display() {
  delete display;
}
 
void Display::setup(int resetPin, bool showIntro) {
  display = new Adafruit_SSD1306(resetPin);
  display->begin(SSD1306_SWITCHCAPVCC, 0x3C);
  if (showIntro) {
    display->display();
    delay(500);
  }
  display->clearDisplay();
}
 
void Display::clearDisplay() {
  display->clearDisplay();
}
 
void Display::draw(int x, int y)
{
  display->drawPixel(x + XX, y + YY, WHITE);
}
 
void Display::show()
{
  display->display();
}
 
void Display::prepareText() {
  display->clearDisplay();
  display->setTextSize(1);
  display->setTextColor(WHITE);
  display->setCursor(XX, YY);
}
 
void Display::print(String &s) {
  display->print(s);
}
 
void Display::println(String &s) {
  display->println(s);
}
```

### main

``` cpp
#define FLIP
 
#include "display.h"
 
const int resetPin = 2;
String opa = "Iagows";
Display dis;
 
void setup()
{
  dis.setup(resetPin);
}
 
void loop() {
//  dis.clearDisplay();
//  for (int i = 0; i < 64; ++i) {
//    for (int j = 0; j < 48; ++j) {
//      dis.draw(i, j);
//    }
//  }
 
  dis.prepareText();
  dis.print(opa);
  dis.show();
  delay(2000);
}
```

## Fliping

In Adafruit_SSD1306.h, change _SSD1306_COMSCANINC_ to 0xC8 and _SSD1306_COMSCANDEC_ to 0xC0

## References

[Wemos - about](http://www.esp8266learning.com/wemos-oled-shield-example.php)

[Wemos - source](https://wiki.wemos.cc/products:retired:oled_shield_v1.1.0)