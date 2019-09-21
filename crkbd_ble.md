## Hardware

Got [Jorne](https://github.com/joric/crkbd/tree/jorne) (Corne with an extra key) PCBs from JLCPCB, assembled wired version, everything seems to work fine. BLE firmware (compatible with original Corne) in progress.

Hardware repository:

* https://github.com/joric/crkbd/tree/jorne

### Pro Micro

Tested and working.

* https://github.com/joric/qmk_firmware/tree/joric-crkbd/keyboards/crkbd (deprecated)

* https://github.com/joric/qmk_firmware/tree/jorne/keyboards/crkbd/keymaps/jorne (new one)

Use `make crkbd:joric` or `make crkbd:jorne` to build my layout.

You may use portions of the original Jian firmware to transfer Jian layout to the Jorne:

* https://github.com/joric/qmk_firmware/tree/joric-jian/keyboards/jian

You just need to update the matrix layout to include an extra key (ROW3/COL0).

### Pro Mini

Trying to use Pro Mini for the slave half. Currently does not work (wrong pinout?)

* https://github.com/joric/qmk_firmware/tree/jorne-pro-mini/keyboards/crkbd

### nRFMicro

* https://github.com/joric/qmk_firmware/tree/nrf52-jorne/keyboards/jorne_ble

Prebuilt binaries:

* [master.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/master.uf2)
* [slave.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/slave.uf2)

Hold 3 thumb keys on power on to reset bonds and enter pairing mode.

Make sure Master (left) half is reversed (solder jumpers on the bottom side). CAREFULLY check the wiring, make
sure VCC and GND match. Double check battery polarity or you will fry the charger.

Master is reversed for legacy split designs, like Iris, Nyquist, etc. just to keep the antenna up on both sides.
For identical boards add or remove `CFLAGS += -DFLIPPED_NRFMICRO` appropriately (rules.mk).

Use provided build scripts to build uf2 binaries:

* https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/build.cmd
* https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/build_slave.cmd

The `echo dfu| plink.exe -serial com26` line is to reset into dfu bootloader, you may just press reset twice.

## Status
### Works

* Bluetooth master/slave, pairing, resetting bonds (hold 3 thumb keys on power on)
* OLED screen (merged from https://github.com/sekigon-gonnoc/qmk_firmware/pull/13)
* Helidox/Corne logo changer script, made in a few minutes ([crkbd_logo_converter.py](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/lib/crkbd_logo_converter.py))

There's also an online Helix font editor: https://helixfonteditor.netlify.com/

![](https://i.imgur.com/I1VA7MW.jpg)

### TODO

* Underglow (only works on master, Raise + Lower + LRST and then LSMOD for RGB modes)

## Issues

There are numerous EEPROM problems in the Sekigon's QMK version ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/)). First of all, `quantum/rgblight.c` doesn't support eeprom other than AVR and even with patched `rgblight.c` eeprom doesn't get written and doesn't restore saved state after reset. Maybe wrong chip or wrong bootloader, I'm investigating. Anyway, `rgblight.c` still needs those `#ifdef __AVR__` removed to even start interacting with eeprom.

## Debugging

You can use QMK nRF52 virtual serial port for debugging nRFMicros. It runs when you plug in the USB cable (see device manager for the list of COM ports), prints debug commands, runs interactive microshell and generally makes your life easier. Send "dfu\n" to reboot into a bootloader mode and upload new firmware (you may override `bootloader_jump()` with `sd_power_gpregret_set(0, DFU_MAGIC_UF2_RESET)` to run UF2 drive). Send "help\n" for the list of available commands.

```
>help
reset   Reset system
adv     Start advertising
dfu     Jump to bootloader
show    Show bonded devices
del     Delete bond information
help    Show this message
```

## Video

[![](http://img.youtube.com/vi/MHdYclGr3EE/0.jpg)](https://youtu.be/MHdYclGr3EE)

## Pictures

* https://imgur.com/a/T2GXaLw

## References

* https://github.com/foostan/crkbd (original Corne keyboard)
* https://github.com/joric/crkbd/tree/jorne (debug version - no firmware, no plates, no cases)