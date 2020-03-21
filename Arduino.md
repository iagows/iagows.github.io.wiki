## Boards

* Uno
* Nano
* Mega

## Chips

* [ATtiny85](ATtiny85)
* [Atmega328P-PU](Atmega328PPU)

## Troubleshot

### If

```
ioctl("TIOCMGET"): Inappropriate ioctl for device
avrdude: ser_send(): write error: Bad file descriptor
avrdude: stk500_send(): failed to send command to serial port
avrdude: stk500v2_ReceiveMessage(): timeout
```

### Then

```
sudo usermod -a -G dialout $USER
```

## Links

[Library tutorial](https://www.arduino.cc/en/Hacking/LibraryTutorial)

[Libs](http://www.alanzucconi.com/2016/05/11/libraries-for-arduino)

[Debounce](https://www.arduino.cc/en/Tutorial/Debounce)