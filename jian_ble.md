Jian BLE is in very early alpha stage but it works with nRFMicro and the original Jian hardware. You might need nRFMicro pinout, see nRFMicro Hardware article. Also please read Software article about building the firmware:

* https://github.com/joric/nrfmicro/wiki/Hardware
* https://github.com/joric/nrfmicro/wiki/Software

## Firmware

### Pro Micro

Wired Jian (regular QMK and Pro Micro with n-mosfet support and precompiled binaries):

* https://github.com/joric/qmk_firmware/tree/joric-jian/keyboards/jian

### BlueMicro

Jian-nRF52832 (works with [Bluemicro V2.0c](https://github.com/jpconstantineau/NRF52-Board) and other nRF52832-based boards):

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_nrf52832

#### nrf52832-related issues (BlueMicro)

Bootloader I used for nRF52832 is `feather_nrf52832_bootloader-0.2.6_s132_6.1.1.hex`.
If there's no radio, try flashing `app_valid_setting_apply_nRF52832.hex`:
```
:020000040007F3
:10F000000100000000000000FE000000FFFFFFFF05
:00000001FF
```

Other issues: https://github.com/joric/nrfmicro/wiki/Issues

### nRFMicro

Jian-BLE (works with nRFMicro boards, and generally all nRF52840-based boards):

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble

## Uploading

Plug in USB cable, double press the reset button, wait till USB Mass Storage drive arrives, drag and drop uf2-converted firmware file there (either master or slave, not both). The keyboard will reboot automatically after the fimware update.

## Default layout

Adjust layer is activated by holding <kbd>Raise</kbd> and <kbd>Lower</kbd> simultaneously.
See the original [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f).

BLE and USB are enabled by default. You would like to restart advertising first.

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Adv. w/o w.list</kbd> restart advertising without whitelist.
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>UF2</kbd> open USB drive for firmware update

![](https://kle-render.herokuapp.com/api/3a6600e58e6d2e0e38c1bfa9e30988ec?7)

See [Jian BLE layout](http://www.keyboard-layout-editor.com/#/gists/3a6600e58e6d2e0e38c1bfa9e30988ec) for BLE shortcuts.
See [keymap.c](https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble/keymaps/default/keymap.c) for reference. All shortcuts are subject to change.

Slave half is symmetrical but unfortunately it doesn't respond to shortcuts before pairing.

## Pairing

The init sequence is to turn on slave keyboard, turn on master keyboard, pair master with the computer (slave is paired with the master automatically using BLEUart link). Optionally (e.g. in case of "Driver error") - delete all bonds on the master. If you're having problems with the slave keyboard, you need to erase bonds there as well. Hold 3 first keys on row 0 on the slave keyboard while powering on (it's thumb keys on Jian).

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>R</kbd> delete bonds on master (R is "Delete Bonds", reboots automatically)

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> delete bonds on slave (3 bottom keys, hold on power on)

## Debugging

Every nrf52 keyboard automatically creates two virtual interfaces on a single USB port - USB HID and USB Serial for debugging. Use terminal at 115200 baud to debug. You can debug both Master and Slave using two USB cables and two ports.

Example output:

```
<info> app: Erase all bonds!
<info> app: Fast advertising.
<info> app: Slave keyboard is disconnected
<info> app: Scanning slave keyboard...
<info> app: Connected to the slave keyboard
```

## Status

### Works

* Master and slave via BLE (all the pairing and slave bonding works just fine)
* Master via USB (slave connected with TRRS cable via i2c works fine as well)

### TODO

* CapsLock and other indicator LEDs
* Backlighting (flashes on init sequence for now, 3 times - master, 2 times - slave)
* Hardware USB/BT switch support (possible with [P0.26 to SW1 via 10K resistor](https://i.imgur.com/TUCRSRN.jpg))
* Advanced keymap features and DIP switches
* RGB underglow

## Pictures

![](https://i.imgur.com/1rkmPIp.jpg)

More pictures: https://imgur.com/a/zUSlpPi

## Video

[![](http://img.youtube.com/vi/7cxeZ5oJXlo/0.jpg)](https://youtu.be/7cxeZ5oJXlo)

## References

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (please read this)
* https://github.com/KGOH/qmk_firmware/tree/dev_branch/keyboards/jian