This article is about [nRFMicro](https://github.com/joric/nrfmicro/wiki/) based wireless keyboard firmware. For the wired version see [[jorne]].

## Firmware repository

* https://github.com/joric/qmk_firmware/tree/nrf52-jorne
* https://github.com/joric/qmk_firmware/tree/nrf52-jorne/keyboards/jorne_ble (layout)

## Downloads

### Latest

* [master.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/master.uf2) (left half)
* [slave.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/slave.uf2) (right half)

### Stable

* [master.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/stable/master.uf2) (left half)
* [slave.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/stable/slave.uf2) (right half)

## TL;DR

This keyboard uses two separate firmware files for master (left half) and slave (right half). 

Master pairs to the computer via Bluetooth HID. To pair the master to the computer reset bonds on master and pair the Bluetooth keyboard as usual.

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Reset</kbd> reset bonds and enter pairing mode on master (left half)

Slave pairs to master automatically (via BLEUart). If slave is not repsonding, reset bonds on slave by holding three thumb keys while powering on (hold keys, flip power switch, then release the keys).

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> (hold on powering on) reset bonds on slave (right half)

To update firmware, plug in USB, double press reset button, drag and drop uf2 file to the USB drive, then flash the slave half the same way.

To charge the batteries you also have to plug the USB cable to the corresponding half, TRRS isn't wired for charging.

LED backlighting doesn't work in Bluetooth mode, works only when USB is plugged in (firmware bug).


## Layout

![](https://kle-render.herokuapp.com/api/df19fba80500d1179dfda8c41b9f221a)

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> shows battery voltage in mV (for debugging)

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
* You can use my [Helidox/Corne logo changer script](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/lib/crkbd_logo_converter.py) or the [online Helix font editor](https://helixfonteditor.netlify.com).

### TODO

* Underglow (only works on master, Raise + Lower + LRST and then LSMOD for RGB modes)

## Issues

* LEDs only light up with USB plugged in, don't know why (internal clock issues?)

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
* https://github.com/joric/nrfmicro (nRFMicro board)
* https://github.com/joric/jorne (Jorne keyboard hardware)