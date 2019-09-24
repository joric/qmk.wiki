Works with [Bluemicro V2.0c](https://github.com/jpconstantineau/NRF52-Board) and other nRF52832-based boards).

* Bootloader: [feather_nrf52832_bootloader-0.2.6_s132_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.6/feather_nrf52832_bootloader-0.2.6_s132_6.1.1.hex) (from [Adafruit releases section](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases))
* Firmware: https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_nrf52832

### Uploading

Same as with nRFMicro (I used SWD programmer), please refer to this article for details:

* https://github.com/joric/nrfmicro/wiki/Software

The software is entirely based on nrf52 fork so all nRFMicro hints apply, except there's no hardware USB so you'd need to upload userspace firmware via SWD programmer as well (I don't use UART).

### Issues

* If there's no radio, try flashing [app_valid_setting_apply_nRF52832.hex](https://github.com/jpconstantineau/BlueMicro_BLE/blob/master/build/app_valid_setting_apply_nRF52832.hex)
* Other issues: https://github.com/joric/nrfmicro/wiki/Issues

### Video

[![](http://img.youtube.com/vi/9wVp8F3dCZs/0.jpg)](https://youtu.be/9wVp8F3dCZs)
