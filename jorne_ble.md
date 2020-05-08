This article is about [nRFMicro](https://github.com/joric/nrfmicro/wiki/) based wireless keyboard firmware. For the wired version see [[jorne]].

Please read nRFMicro software article first:

* https://github.com/joric/nrfmicro/wiki/Software

## TL;DR

This keyboard uses two separate firmware files for master (left half) and slave (right half). 

Master pairs to the computer via Bluetooth HID. To pair the master to the computer reset bonds on master with <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Win</kbd> and pair the Bluetooth keyboard as usual.

Slave pairs to master automatically via BLEUart. Reset bonds on slave by holding three thumb keys <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>BckSp</kbd> while powering on (turn slave on, release keys). Turn master on to connect.

To charge the battery you have to plug USB cable in the corresponding half, TRRS cable is not used in wireless mode and it isn't wired for charging.

## Layout

![](https://kle-render.herokuapp.com/api/df19fba80500d1179dfda8c41b9f221a)

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> types battery voltage in mV (for debugging)

## Firmware repository

* https://github.com/joric/qmk_firmware/tree/nrf52-jorne
* https://github.com/joric/qmk_firmware/tree/nrf52-jorne/keyboards/jorne_ble (keymap)

## Uploading

To update firmware, plug in USB in the corresponding half (left is master, right is slave), double press reset button, drag and drop uf2 file to the USB drive, then flash the other half the same way.

### Stable

* [master.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/stable/master.uf2) (left half)
* [slave.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/stable/slave.uf2) (right half)

### Latest

* [master.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/master.uf2) (left half)
* [slave.uf2](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/precompiled/slave.uf2) (right half)

## Building

Use provided build scripts to build uf2 binaries:

* https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/build.cmd
* https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/build_slave.cmd

The `echo dfu| plink.exe -serial com26` is to reset into bootloader, you may just press reset twice.

## Status
### Works

* Bluetooth master/slave, pairing, resetting bonds (hold 3 thumb keys on power on)
* OLED screen (merged from https://github.com/sekigon-gonnoc/qmk_firmware/pull/13)
* You can use my [Helidox/Corne logo changer script](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/lib/crkbd_logo_converter.py) or the [online Helix font editor](https://helixfonteditor.netlify.com).

### TODO

* Underglow (only works on master, press Raise + Lower + rgbrst and rgbmod), see [#28](https://github.com/sekigon-gonnoc/qmk_firmware/issues/28)

**FIXED**

## Issues

* LEDs only light up with USB plugged in

See https://github.com/sekigon-gonnoc/qmk_firmware/issues/28

Figures out it was an explicit condition in ws2812 driver:
```patch
diff --git a/drivers/nrf52/ws2812.c b/drivers/nrf52/ws2812.c
index 048f020ff..57b5f8ec5 100644
--- a/drivers/nrf52/ws2812.c
+++ b/drivers/nrf52/ws2812.c
@@ -38,10 +38,7 @@ void pwm_handler(nrfx_pwm_evt_type_t event_type) {
 }
 
 void ws2812_setleds(LED_TYPE *ledarray, uint16_t number_of_leds) {
-  if (nrfx_power_usbstatus_get() == NRFX_POWER_USB_STATE_CONNECTED ||
-      nrfx_power_usbstatus_get() == NRFX_POWER_USB_STATE_READY) {
-    ws2812_setleds_pin(ledarray, number_of_leds, RGB_DI_PIN);
-  }
+  ws2812_setleds_pin(ledarray, number_of_leds, RGB_DI_PIN);
 }
 
 void ws2812_setleds_pin (LED_TYPE *ledarray, uint16_t number_of_leds,uint8_t pinmask){
```

There are still numerous EEPROM problems in the Sekigon's QMK version ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/)). First of all, `quantum/rgblight.c` doesn't support eeprom other than AVR and even with patched `rgblight.c` eeprom doesn't get written and doesn't restore saved state after reset. Maybe wrong chip or wrong bootloader, I'm investigating. Anyway, `rgblight.c` still needs those `#ifdef __AVR__` removed to even start interacting with eeprom.

**Everything RGB-related fixed by me, 8 May 2020**

* Double reset is not working

This is pretty obvious when EXT_GND is off (on nRFMicro 1.1 and the stable firmware) reset button doesn't work too because it uses external GND bus. Either use tweezers on B- and RST or send "dfu" to the debugging serial port to reset to bootloader programmatically. Possible software solution would be checking if usb is USB plugged in and enable the power accordingly (see code above).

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
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (original fork)
* https://blog.ottijp.com/2019/10/12/corne-cherry-ble-wireless/ (BMP + Corne, in Japanese)
* https://github.com/ottijp/qmk_firmware/tree/nrf52/keyboards/crkbd_ble (another nrf52 fork for BMP + Corne)