This article is about Pro Micro-based [Jorne](https://github.com/joric/jorne/wiki) firmware. For the [nRFMicro](https://github.com/joric/nrfmicro/wiki) firmware see [[crkbd_ble]].

## Precompiled binaries

This firmware supports Jian layout, OLED screens and 56 leds, including ambient-only versions:

* [crkbd_rev1_jorne.hex](https://github.com/joric/qmk/releases/download/jorne/crkbd_rev1_jorne.hex)

## Layout

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>rgbtog</kbd> turn RGB on and off
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>rgbrst</kbd> reset and sync RGB backlighting
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>rgbmod</kbd> switch between RGB modes

![](https://kle-render.herokuapp.com/api/df19fba80500d1179dfda8c41b9f221a)


* Same in KLE format: [Jorne layout](http://www.keyboard-layout-editor.com/#/gists/df19fba80500d1179dfda8c41b9f221a)
(also see the original [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f)).

## Building

Build as `make crkbd:jorne` (also compatible with default firmware, extra key can be snapped off).

* https://github.com/joric/qmk_firmware/tree/jorne/keyboards/crkbd/keymaps/jorne

## Uploading

Either build or download the latest .hex from the [Releases](https://github.com/joric/qmk/releases) section.

To upload the firmware, press Reset shortly and run this within 8 seconds (assuming COM11 is Pro Micro bootloader port, you can peek it up in Device Manager or using dmesg):

```
avrdude -p atmega32u4 -P COM11 -c avr109  -e -U flash:w:crkbd_rev1_jorne.hex
```

You'd also need to flash left hand ([eeprom-lefthand.eep](https://github.com/joric/qmk/blob/master/quantum/split_common/eeprom-lefthand.eep)) and right hand ([eeprom-righthand.eep](https://github.com/joric/qmk/blob/master/quantum/split_common/eeprom-righthand.eep)) EEPROM settings to the halves (the same way) to have an ability to plug USB in both sides and support swap shortcut. These files are the part of QMK (see quantum/split_common folder).

Flash both left and right halves accordingly (insert USB in the corresponding half, press reset):

```
avrdude -p atmega32u4 -P COM11 -c avr109 -U eeprom:w:eeprom-lefthand.eep # left half
avrdude -p atmega32u4 -P COM11 -c avr109 -U eeprom:w:eeprom-righthand.eep # right half
```
Note that you don't need TRRS (4-pin) cable to connect the halves while typing, you can use any TRS (3-pin) audio cable because Jorne uses software duplex serial with a single data wire.

## Misc

There is also experimental [jorne-rgbm](https://github.com/joric/qmk/tree/jorne-rgbm/) branch where I'm trying advanced RGB matrix effects such as digital rain (also see [#5998](https://github.com/qmk/qmk_firmware/pull/5998)):

* RGB matrix: https://github.com/joric/qmk/blob/jorne-rgbm/keyboards/crkbd/rev1/rev1.c
* Layout: https://github.com/joric/qmk/tree/jorne-rgbm/keyboards/crkbd/keymaps/joric

Also see [[crkbd_ble]] for the wireless version.

## References

* https://github.com/joric/jorne/wiki (Jorne keyboard hardware)