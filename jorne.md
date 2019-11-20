This article is about Pro Micro-based firmware. For the [nRFMicro](https://github.com/joric/nrfmicro/wiki) firmware see [[crkbd_ble]].

## Hardware

Please read Jorne keyboard hardware wiki: https://github.com/joric/jorne/wiki.

## Source code

Build as `make crkbd:jorne` (also compatible with default firmware, extra key can be snapped off).

* https://github.com/joric/qmk_firmware/tree/jorne/keyboards/crkbd/keymaps/jorne

## Layout

* Press <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>RGBrst</kbd> to reset and sync RGB backlighting
* Press <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>RGBmd</kbd> to switch between RGB modes

![](https://kle-render.herokuapp.com/api/df19fba80500d1179dfda8c41b9f221a?5)

* Same in KLE format: [Jorne layout](http://www.keyboard-layout-editor.com/#/gists/df19fba80500d1179dfda8c41b9f221a)
(also see the original [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f)).

### RGB matrix

Firmware above supports basic RGB effects built in QMK but there is also experimental [jorne-rgbm](https://github.com/joric/qmk/tree/jorne-rgbm/) branch where I'm trying advanced RGB matrix effects such as digital rain (also see [#5998](https://github.com/qmk/qmk_firmware/pull/5998)):

* RGB matrix: https://github.com/joric/qmk/blob/jorne-rgbm/keyboards/crkbd/rev1/rev1.c
* Layout: https://github.com/joric/qmk/tree/jorne-rgbm/keyboards/crkbd/keymaps/joric
