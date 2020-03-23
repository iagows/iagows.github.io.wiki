## Configuration

If you didn't change the configuration, the values are as follow:

| Name | Value |
|------|-------|
| Name | HC-05 |
| Mode | Slave |
| PSWD | 1234 or 0000 |
| Baud Rate | 38400 (AT mode) or 9600 normal mode |

## Wires

The blue  [resistor](Components#resistors) is 100Ω and the other is 200Ω

<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Bluetooth_wiring.jpg" alt="Bluetooth wiring" width="800"></img>

### Other type

Sometimes there's no "key" pin, so do it like this:

<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Hc05key.png" alt="Hc05 key" width="500"></img>

## Code

### AT Commands

The LED on the HC-05 should blink at 2-second intervals. This shows that the HC-05 is in AT mode. Run the following code:

``` cpp
void setup() {
  pinMode(9, OUTPUT);
  digitalWrite(9, HIGH);
  Serial.begin(9600);
  Serial.println("Enter AT commands:");
  Serial3.begin(38400);
}
 
void loop() {
  // Keep reading from HC-05 and send to Arduino
  // Serial Monitor
  if (Serial3.available())
    Serial.write(Serial3.read());
 
  // Keep reading from Arduino Serial Monitor
  //  and send to HC-05
  if (Serial.available())
    Serial3.write(Serial.read());
}
```

Compile and upload the code. In the first time you have to configure it. Open the serial monitor set 9600 and Both NL & CR and test:

| Command    | Response          | Parameter | ?     |
|------------|:-----------------:|-----------|-------|
| AT         | OK                | None      | Test  |
| AT+RESET   | OK                | None      | Reset |
| AT+VERSION | +VERSION: <value> | None      | Returns the software version |
| AT+ORGL    | Ok                | None      | Restore to defaults          |
| AT+ADDR?   | +ADDR: <value>    | None	     | Bluetooth address            |
| AT+NAME?   | +NAME: <value> or OK/FAIL | None     | Device name              |
| AT+NAME=<value>  | OK          | the new name     | Sets the device name     |
| AT+PSWD?         | +PSWD: <value> or OK | None    | Device password          |
| AT+PSWD= <value> | OK          | the new password | Sets the device password |
| AT+UART?   | +UART: <value1><value2><value3> | None | Device baud rate       |
| AT+UART=<value1><value2><value3> | OK | Value1 = the new device baud rate (4800 9600 19200 38400 57600 115200 23400 460800 921600 1382400), Value2 = stop bit (0: 1 bit, 1: 2 bits), Value3 = parity bit (0: none, 1: odd, 2: even) | Sets the device baud rate, stop bit and parity bit |

## Usage

### Wiring
<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Bluetooth_wiring2.jpg" alt="Bluetooth wiring" width="800"></img>

The signal from [Arduino](arduino) is 5V, but this module accepts 3.3V. [Dividing the voltage](Circuits#voltage-divider-circuit)