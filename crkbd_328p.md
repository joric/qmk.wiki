Trying to use Pro Mini for the slave half. See crkbd_328p for the simpler example that actually works and does not hang.

* https://github.com/joric/qmk_firmware/tree/jorne-pro-mini/keyboards/crkbd (hangs)
* https://github.com/joric/qmk_firmware/tree/jorne-pro-mini/keyboards/crkbd_328p (works)

Use FTDI serial at 57600 baud to flash and read debug messages from crkbd_328p matrix.

## Issues

* VUSB driver hangs in the loop without actual USB. The secret is to disable VUSB driver (see vusb/main.c).
* B5 cannot be used as input on Pro Mini (it's a built-in LED with load resistor). You need to desolder the LED.

![](https://i.imgur.com/HM5wx9k.jpg)

* No master/slave serial connection. Need to rewrite serial.c from INT2 to PCINT13.
* No RGB
* No OLED

## Pro Micro
* [Product page](https://www.sparkfun.com/products/12640)
* [Schematic](http://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Pro_Micro_v13b.pdf)
* [Pinout](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/ProMicro16MHzv1.pdf)

## Pro Mini
* [Product page](https://www.sparkfun.com/products/11113)
* [Schematic](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Arduino-Pro-Mini-v14.pdf)
* [Pinout](https://cdn.sparkfun.com/assets/d/5/2/f/0/ProMini16MHzv2.pdf)

## Hardware changes

* Second reset on Pro Mini should be desoldered (see GND/GND side on Pro Micro)
* Built-in LED at pin 13 (B5) should be desoldered (B5 is used in the matrix as input)

## Pinout

Pinout is vastly different as well, atmega328p has different wiring (see pins marked Pxx):

```cpp
#if defined(__AVR_ATmega328P__) // Pro Mini
#define MATRIX_ROW_PINS { D4, D5, D6, D7 }
#define MATRIX_COL_PINS { C3, C2, C1, C0, B5, B4 }
#else // default Crkbd Pro Micro layout
#define MATRIX_ROW_PINS { D4, C6, D7, E6 }
#define MATRIX_COL_PINS { F4, F5, F6, F7, B1, B3 }
#endif
```

![](https://i.imgur.com/DgnWuBE.jpg)

![](https://i.imgur.com/V14d3vf.jpg)

## Crkbd Schematic

![](https://i.imgur.com/3FvwNdU.jpg)

![](https://i.imgur.com/FBFUenv.jpg)
