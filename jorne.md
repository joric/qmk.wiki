This article is about Pro Micro-based [Jorne](https://github.com/joric/jorne/wiki) firmware. For the [nRFMicro](https://github.com/joric/nrfmicro/wiki) firmware see [[jorne_ble]].

## Firmware repository

* https://github.com/joric/qmk/tree/jorne
* https://github.com/joric/qmk/tree/jorne/keyboards/crkbd/keymaps/jorne (keymap)

## Hardware

* https://github.com/joric/jorne/

## Layout

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>rgbtog</kbd> turn RGB on and off
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>rgbrst</kbd> reset and sync RGB backlighting
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>rgbmod</kbd> switch between RGB modes

![](https://kle-render.herokuapp.com/api/df19fba80500d1179dfda8c41b9f221a)

* Same in KLE format: [Jorne layout](http://www.keyboard-layout-editor.com/#/gists/df19fba80500d1179dfda8c41b9f221a)
(also see the original [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f)).

## Uploading firmware

This firmware supports Jian layout, OLED screens and 56 LEDs, including ambient (12 LED) versions:

* [crkbd_rev1_jorne.hex](https://github.com/joric/qmk/releases/download/jorne/crkbd_rev1_jorne.hex) (the latest .hex from the [Releases](https://github.com/joric/qmk/releases) section)

To upload the firmware, press Reset shortly and run this within 8 seconds (assuming COM11 is Pro Micro bootloader port, you can peek it up in reset mode using Device Manager or Dmesg):

```
avrdude -p atmega32u4 -P COM11 -c avr109  -e -U flash:w:crkbd_rev1_jorne.hex
```

You'd also need to flash left and right hand with EEPROM settings (.eep files). These files are part of QMK (see quantum/split_common folder), they allow to swap USB cable and support swap shortcut.

EEPROM settings for the left half, flash to the left half ([eeprom-lefthand.eep](https://raw.githubusercontent.com/qmk/qmk_firmware/master/quantum/split_common/eeprom-lefthand.eep)):
```
avrdude -p atmega32u4 -P COM11 -c avr109 -U eeprom:w:eeprom-lefthand.eep
```
EEPROM settings for the right half, flash to the right half ([eeprom-righthand.eep](https://raw.githubusercontent.com/qmk/qmk_firmware/master/quantum/split_common/eeprom-righthand.eep)):
```
avrdude -p atmega32u4 -P COM11 -c avr109 -U eeprom:w:eeprom-righthand.eep
```

So you'd need to flash each half with the main firmware and then with eep settings.

## Building

The firmware is compatible with crkbd keymaps (extra key can be snapped off). You can either:

* Checkout and build my jorne fork: https://github.com/joric/qmk/tree/jorne
* (Or) copy keymap from [keyboards/crkbd/keymaps/jorne](https://github.com/joric/qmk/tree/jorne/keyboards/crkbd/keymaps/jorne) to your QMK and build from there

To build, run `make crkbd:jorne` from the QMK root directory.

## Misc

### Corne logo changer

Use Helix font editor (https://helixfonteditor.netlify.app) to edit your glcdfont.c.

![](https://i.imgur.com/1HDrd1P.png)

I've also made a small [crkbd_logo_converter.py](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/lib/crkbd_logo_converter.py) script, but the site is better.

### USB Mass Storage Bootloader

It's possible to flash USB Mass Storage bootloader and use USB Drive for updates but it costs 2Kb:

* https://github.com/joric/lufa/wiki

### jorne-rgbm

There is also an experimental [jorne-rgbm](https://github.com/joric/qmk/tree/jorne-rgbm/) branch where I'm trying advanced RGB matrix effects such as digital rain (also see [#5998](https://github.com/qmk/qmk_firmware/pull/5998)). Remapping a physical RGB LEDs location is pretty complicated.

* RGB matrix: https://github.com/joric/qmk/blob/jorne-rgbm/keyboards/crkbd/rev1/rev1.c
* Layout: https://github.com/joric/qmk/tree/jorne-rgbm/keyboards/crkbd/keymaps/joric

### jorne-split-common
(New!) There's also an experimental [jorne-split-common](https://github.com/joric/qmk/tree/jorne-split-common/keyboards/jorne) branch, QMK split_common based (forked from Kyria) that uses the latest split_common features (Corne is not yet converted to split_common). Note that its current version made for 128x64 display (for debugging).

## References

* https://github.com/joric/jorne/wiki (Jorne keyboard hardware wiki)