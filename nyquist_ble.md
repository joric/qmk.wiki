## Pro Micro

Tested and working. Had to add backlighting shortcuts (BL_INC/BL_DEC) for white LEDs:

* https://github.com/joric/qmk/tree/joric-nyquist/keyboards/keebio/nyquist/keymaps/joric

Use `make keebio/nyquist:joric` to build and upload `keebio_nyquist_rev2_joric.hex`.

Keymap:

* Press <kbd>Lower</kbd> + <kbd>Raise</kbd> + <kbd>led+</kbd> or <kbd>led-</kbd> to adjust LED brightness
* Press <kbd>Lower</kbd> + <kbd>Raise</kbd> + <kbd>rgbmod</kbd> to switch RGB ambient mode 

![](https://kle-render.herokuapp.com/api/bbb779865634b93ee74e4f055eecc6de?5)

* KLE: http://www.keyboard-layout-editor.com/#/gists/bbb779865634b93ee74e4f055eecc6de

### BlueMicro v2.0c

BlueMicro BLE firmware, tested and working (no backlighting support yet):

* https://github.com/joric/BlueMicro_BLE/tree/joric-nyquist/firmware/keyboards/nyquist

Wireless QMK nrf52 for BlueMicro v2.0c is still in progress, here's a starting point:

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/nyquist_nrf52832

### nRFMicro

Haven't tried yet, maybe you?

## Video

[![](http://img.youtube.com/vi/35nr770rzKE/0.jpg)](https://youtu.be/35nr770rzKE)

## Pictures

![](https://i.imgur.com/3zVeviB.jpg)

![](https://i.imgur.com/a1YCT20.jpg)

Plates are made from aluminum PCBs by ALLPCBs (they are very cheap), see https://www.allpcb.com/pcb/aluminum_substrate.html

More pictures: https://imgur.com/a/vaXiclC

## References

* https://keeb.io/products/nyquist-keyboard
* https://github.com/jpconstantineau/BlueMicro_BLE
* https://github.com/jpconstantineau/NRF52-Board
