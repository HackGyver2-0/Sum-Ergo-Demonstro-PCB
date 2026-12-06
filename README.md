![Sum Ergo Demonstro](readme-image.jpg)

# Sum Ergo Demonstro RP2350 Demo - Custom PCB

This repository contains a custom double-layer PCB design for running the [Sum Ergo Demonstro demo](https://www.linusakesson.net/scene/sum-ergo-demonstro/index.php) by Linus Åkesson on an Raspberry Pi Pico 2.

Folders:
- JSON : EasyEDA schematics/pcb
- firmware : firmware for your pico2


## 📦 Bill of Materials (BOM)

| Qty | Component               | Specification           |
|-----|-------------------------|--------------------------|
| x1  | Jack socket 3,5 mm      | PJ-307N5                 |
| x2  | Tactile Switch          | SMD tact switch 6x6x7mm  |
| x2  | Film Capacitor          | 100nF(104) 100V P5mm     |
| x2  | Film Capacitor          | 10nF(103) 100V P5mm      |
| x1  | Electrolytic Capacitor  | 10uF                     |
| x2  | Resistor                | 1 kΩ                     |
| x1  | DVI Adapter Socket      | Adafruit 5957            |
| x1  | Raspberry Pi Pico 2     | RP2350                   |

I got all my parts from AliExpress.


## 🔩 Recommended Soldering Order

from lowest to tallest component:

- Resistors (1kΩ ×2): lowest profile, easiest to start with
- Film capacitors 10nF (×2): small and flat
- Film capacitors 100nF (×2):slightly bigger
- Tactile switches (×2): flat enough but bulkier
- 3.5mm jack socket: mechanically large
- Electrolytic capacitor 10µF: mind the polarity (+ to 3V3)
- DVI socket
- Raspberry Pi Pico 2: last
