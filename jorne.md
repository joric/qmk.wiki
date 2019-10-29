Jian-Like layout for the Jorne keyboard (Pro Micro version). For [nRFMicro](https://github.com/joric/nrfmicro/wiki) firmware see [[crkbd_ble]].

## New! 

Featured by [Xah Lee](http://xahlee.info) in his [live stream (29 Oct. 2019)](https://youtu.be/7ix1l3GHVdY). Timestamp is [35:16](https://youtu.be/7ix1l3GHVdY?t=2116).

__Like I said, you can go to the moon without a computer, so, you know, the thing we are talking about is 40% keyboard, which means only 40 keys. It's very hard to type Chinese, Japanse, Russian with 40% keyboard. It's like doubling your work. Yeah, you can. But if you need to type that two hours a day you gonna see a doctor within a month.__

## Downloads

All the latest gerbers and plate design files are in the hardware repository:

* https://github.com/joric/crkbd/tree/jorne

## Keymap

Build as `make crkbd:jorne` (also compatible with default firmware, extra key can be snapped off):

* https://github.com/joric/qmk_firmware/tree/jorne/keyboards/crkbd/keymaps/jorne

![](https://kle-render.herokuapp.com/api/df19fba80500d1179dfda8c41b9f221a?5)

* Same in KLE format: [Jorne layout](http://www.keyboard-layout-editor.com/#/gists/df19fba80500d1179dfda8c41b9f221a)
(also see the origial [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f)).

## Bill of Materials

Use combined trackable shipping if it's the same seller, it is much faster and more reliable than economy shipping.

* [128x32 White OLED](https://www.aliexpress.com/item/32798439084.html) $1.57 (need 2), [Pro Micros](https://www.aliexpress.com/item/32849563958.html) $3.20 (need 2), [1N4148](https://www.aliexpress.com/item/32346066945.html) (need 44), same seller
* [SK6812 3535 BL](https://www.aliexpress.com/item/32623583544.html) LEDs, you need 12 (6 per half for ambient), or 56 for RGB ($6.56 for 50 pcs)
* [TRRS sockets, PJ320A (20 pcs)](https://www.aliexpress.com/item/32368285821.html), $1.32
* [TRRS cable (angled, 15 cm)](https://www.aliexpress.com/item/32887579795.html), $1.59
* [M2 screws](https://www.aliexpress.com/item/32950593680.html) (6mm 28 pcs), [M2 standoffs](https://www.aliexpress.com/item/32597776358.html) (6mm 14 pcs, 10mm 4 pcs), same seller

Use 6mm standoffs for the 3mm plate (8mm standoffs for the 1.5mm plate), 10mm for OLED.

### Optional

* [1N5819 (SMD Shottky diodes, SOD-123)](https://www.aliexpress.com/item//32849879904.html) $0.86 for 100 pcs (1.1mm vs 1.6mm 1N4148)
* [3.5mm pin headers](https://www.aliexpress.com/item/32888288845.html) to hotswap OLED and Pro Micros
* [3mm legs (3m bumpons)](https://www.aliexpress.com/item/32912066603.html) (black), [another ones](https://www.aliexpress.com/item/32680543746.html) (clear)
* [DIP 3x6x4.3mm tactile push button (30 pcs)](https://www.aliexpress.com/item/32901277211.html), $0.56

## PCB Manufacturers and laser cutting services

### [JLCPCB.com](https://jlcpcb.com)
*  $13.15 for 5x black Jorne Classic PCBs (152x92mm) including shipping and $5 shipping coupon (was $9.88 in early 2019, with all the discounts and $8 coupon).

### [Elecrow](https://www.elecrow.com)

Cuts acrylic glass for cheap (ask techsupport@elecrow.com for a quote).

* Ordered [5 sets](https://i.imgur.com/T2h6KQt.jpg) ([20x30cm](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)) for $35 (including shipping) in 3mm black translucent acrylic
* 5 half-sets (15x20cm) would probably cost ~$20 with shipping (they ship in multiple of 5)
* You use also try this form: https://www.elecrow.com/5pcs-acrylic-laser-cutting-service.html
* Elecrow cuts SS and other metals but expensive ([$125](https://i.imgur.com/1un6vrP.jpg) for 2 steel plates, [$90](https://i.imgur.com/nekHJft.jpg) for aluminum)
* Full Lily58 case (2 sets of plates) in black opaque acrylic (502) quoted $9 (plus $4 shipping)

Black 3mm translucent acrylic (color 2025) looks like this ([maybe use 4mm](https://i.imgur.com/mkYrKNo.png) for 3 layers):

![](https://i.imgur.com/rl9kyWJ.jpg)

### [AllPCB](https://www.allpcb.com/online_pcb_quote.html)

* Makes aluminum PCBs for cheap ([$1.7 a pcs](https://i.imgur.com/iHIoq3L.jpg) plus shippping). Read more about aluminum PCBs here: https://www.allpcb.com/pcb/aluminum_substrate.html
(they are 1.5mm raw aluminum on one side and 0.1mm dielectric layer with copper and mask on the other side, so they're not really reversible).
It's [the very same](https://i.imgur.com/wSkKd1G.jpg) material [keeb.io](https://keeb.io/) used in [nyquist plates](https://keeb.io/collections/cases-plates/products/stainless-steel-nyquist-plates).
* AllPCB also has a daughter company that cuts acrylic: https://www.jrpanel.com/panel/acrylicbuy/ but it's not cheap.

### [GDCTECH Store at Aliexpress](https://www.aliexpress.com/item/32966756953.html)
* Cuts 1.5mm carbon, $67 including shipping for 40x50cm sheet

### [Laserboost](https://laserboost.com)
* 40 EUR for steel and 60 EUR for aluminum for 12x35cm sheet (plus 14 EUR shipping)

### [Ponoko](https://make.ponoko.com)
*  quotes [tilting-tenting-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)
(3mm clear acrylic) for [$14.85](https://github.com/joric/crkbd/raw/jorne/images/quote.png) (with free shipping to USA, **shipping to other countries starts from $65**, unfortunately). They have gray translucent acrylic in stock.
Mind that hotswap version needs 1.5mm plate or switches won't snap.


## Modification

In order to make your own Corne clone, you need to do the following:

* Fix "find segment with an endpoint" errors on Alt+3 (https://github.com/foostan/crkbd/pull/21)
* Fix the schematic (add extra key to the free row, extra LED to the strip)
* Press Ctrl+Q to update the PCB (uncheck "Delete extra footprints")
* Fix the 1.75u footprint for the autorouting (move pads a little bit apart)
* Export "Specctra DSN" file, run Freerouting, import Specctra session file
* Use "Create Corner" for the Zone Outlines, move corners to match the new outline
* Plot with "Use Protel filename extensions", drill with "PTH and NPTH in a single file"

Note I did not reroute the whole board, just autorouted a few new traces and it worked.

## Trackpoint

You only need 4 wires, so it can work as a drop-in module replacement for the OLED screen.

There are no mouse buttons/gestures on the Lenovo trackpoints (pins are input only, for PS/2), so just define mouse keys in your layout.

* Deskthority wiki: https://deskthority.net/wiki/TrackPoint_Hardware
* T400 deskthority thread: https://deskthority.net/viewtopic.php?f=7&t=7678
* X60 geekhack thread: https://geekhack.org/index.php?topic=8971
* QMK: https://github.com/qmk/qmk_firmware/tree/master/keyboards/handwired/trackpoint
* QMK Trackpoint Tutorial: https://github.com/alonswartz/trackpoint
* T60/T400 keyboard ($10.32) https://www.aliexpress.com/item/32839727211.html * got that one
* T60/T400 keyboard ($9.50) https://www.aliexpress.com/item/4000195293270.html
* X60/X61 keyboard ($9.50) https://www.aliexpress.com/item/4000195935613.html
* X100 keyboard ($9.80) https://www.aliexpress.com/item/4000195477827.html
* T40 keyboard ($17.99) https://www.aliexpress.com/item/32827348727.html * smaller size

![](https://i.imgur.com/iw6b7HX.jpg)

4.7K pull up resistors can be emulated in software. The 2.2 uF capacitor can be replaced with larger capacity (10 uF) if needed, it doesn't really matter. The 2.2 uF capacitor and 100K resistor circuit is for resetting the board on power on (you need less pins this way).

![](https://i.imgur.com/uKDKTnR.png)

You can also buy T40/R40 trackpoint, it is much smaller than T60/T400 (though more expensive).
T40 trackpoint is about 26x37mm, T400 trackpoint is 30x30 mm.
T60 might be even better because it can be cut in half to the size of Pro Micro.

![](https://i.imgur.com/GFtlBgz.png)

rules.mk:
```conf
PS2_MOUSE_ENABLE = yes
PS2_USE_BUSYWAIT = yes
```

config.h:
```cpp
//#define SSD1306OLED // no display (in favor of trackpoint)

#ifdef PS2_USE_BUSYWAIT
#   define PS2_CLOCK_PORT  PORTD
#   define PS2_CLOCK_PIN   PIND
#   define PS2_CLOCK_DDR   DDRD
#   define PS2_CLOCK_BIT   0
#   define PS2_DATA_PORT   PORTD
#   define PS2_DATA_PIN    PIND
#   define PS2_DATA_DDR    DDRD
#   define PS2_DATA_BIT    1
#endif

#define PS2_MOUSE_INVERT_Y
#define PS2_MOUSE_SWAP_XY //needs patched ps2_mouse.c
```

ps2_mouse.c:
```cpp
static inline void ps2_mouse_convert_report_to_hid(report_mouse_t *mouse_report) {
...
#ifdef PS2_MOUSE_SWAP_XY
    uint8_t tmp = mouse_report->x;
    mouse_report->x = mouse_report->y;
    mouse_report->y = tmp;
#endif
}
```

### RGB matrix

There is also experimental [joric-crkbd](https://github.com/joric/qmk_firmware/tree/joric-crkbd/) branch where I'm trying RGB matrix (also see [#5998](https://github.com/qmk/qmk_firmware/pull/5998)):

* https://github.com/joric/qmk_firmware/tree/joric-crkbd/keyboards/crkbd/keymaps/joric
* https://github.com/joric/qmk_firmware/blob/joric-crkbd/keyboards/crkbd/rev1/rev1.c

## Archive

### Jorne Classic 2.0

Version 2.0 has been already assembled and checked, everything works fine.

* [jorne-classic-2.0-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.0-gerbers.zip)
* [jorne-classic-2.0.png](https://github.com/joric/crkbd/raw/jorne/images/jorne-classic-2.0.png) (image)

**WARNING** no mounting holes and ground zones in this revision (lost in conversion)! See 2.1 boards in the [hardware repository](https://github.com/joric/crkbd/tree/jorne).

## JLCPCB Rant

Added two nRFMicro boards to the gerbers, NO other changes.

To merge your boards, start pcbnew by itself without starting the entire KiCad application. Then open one of the .kicad_pcb files. Then, use the "File" - "Append Board" command to bring in another PCB layout, edit edge cuts and plot the gerbers ([picture](https://github.com/joric/crkbd/raw/jorne/images/jorne-cherry-nrfmicro-2.1.png)).

JLCPCB apparently treats those two as separate designs and asks for additional $24.

```
to: support@jlcpcb.com

I was trying to manufacture prototype boards using attached gerbers (also see the
picture https://i.imgur.com/qTdJm5N.jpg). The PCB got suspended (probably because
I added my nRFMicro board to the design) despite all those parts are complimentary.
It's impossible to distinguish those 2 (or 4?) separate designs automatically,
so I assume human factor, the auditor is just trying to earn some money for the company.

So far I've cancelled the order and refunded the money.
I'm not going to reorder two bords separately so your auditor just've lost a bunch
of money instead of saving them.

Could you please tell me how to place those boards properly to pass the audit?
I wouldn't really like to cut the boards with scissors or something,
because 1 milled slot doesn't really cost anything and that would be highly illogical
and weird for the users who would try to order those opensourced boards using JLCPCB.
```

Their reply:

```
from: support@jlcpcb.com

Dear client, thank you for your email.
After checking your file there are 2 different designs in your file.
Due to our company policy, if you have more than 1 design we will charge you extra fee.
And if you wanna pass the system and don't wanna to pay for the extra fee,
I suggest you remove the slot between the 2 boards.
```

I had to remove miling slot between two different "designs" as stated here: https://support.jlcpcb.com/article/49-pcb-panelization.
They suggest then to use something sharp to cut a groove and break the daughter board off.

**Upd:** Apparently that was not enough, I'm still getting "suspended". **DO NOT ORDER** combined "designs" on JLCPCB, you will lose your coupons on cancelled orders. ALLPCBs might be okay though, as they don't really mind different "designs" as long as it fits PCB's width and height.

## Archived case files

In case Inkscape-compatible dxfs don't work for you, here's an archive in .ai (and other) formats:

* Simple case:
[top-bottom-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne.ai)
| [top-bottom-jorne.dxf](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne.dxf)
| [top-bottom-jorne.png](images/top-bottom-jorne.png)
* Tilting-tenting case:
[tilting-tenting-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)
| [tilting-tenting-jorne.dxf](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.dxf)
| [tilting-tenting-jorne.png](https://github.com/joric/crkbd/raw/jorne/images/tilting-tenting-jorne.png)
* Metal plate (14.00mm cutouts):
[top-bottom-jorne-plate.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne-plate.ai)
| [top-bottom-jorne-plate.dxf](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne-plate.dxf)
| [top-bottom-jorne-plate.png](images/top-bottom-jorne-plate.png)


## Pictures

![](https://i.imgur.com/Z33wqHx.jpg)

![](https://i.imgur.com/riiHjx8.jpg)

![](https://i.imgur.com/82Dx6WD.jpg)

![](https://i.imgur.com/O1XTOhJ.jpg)

More pictures: https://imgur.com/a/T2GXaLw

## TODO

* ALLPCB version with embedded trackpoint/trackball/nrfmicro daughter PCBs
* Extra mosfet circuit for cutting power off RGB LEDs and OLED screen
* Maybe use double-row (4x2) header for OLED (Pro Micro still has 4 unused GPIOs)
* Li-Po battery header
* Speaker header
* Larger mounting holes for Nylon standoffs (?)

## References

* https://github.com/foostan/crkbd
* https://github.com/joric/nrfmicro/wiki/Corne-BLE
* https://hackaday.io/project/167075-thumbmouse/log/166999-of-trackballs-and-trackpads
* https://vlukash.com/2019/01/15/trackpad-in-keycap-corne-crkbd-keyboard/ (trackpad)
* https://github.com/germ/gergo-trackball (gballin, blackberry trackball)
* https://yskoht.hatenablog.com/entry/2018/05/01/011027 (helix mod with analog joystick)
* https://github.com/joric/qmk_firmware/wiki/crkbd_ble (nRFMicro firmware in progress)
* http://www.40percent.club
* https://splitkb.com
* https://gergo.ca
* https://keeb.io

