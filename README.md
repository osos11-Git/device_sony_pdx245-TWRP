# OrangeFox device tree for Xperia 1 VI

Xperia 1 VI (codenamed _"pdx245"_) is a high end smartphone from Sony.

It was announced & released on May 2024.

## Device specifications

Basic   | Spec Sheet
-------:|:-------------------------
SoC     | Snapdragon® 8 Gen 3 (SM8650)
CPU     | 1x3.3 GHz Cortex-X4 & 3x3.2 GHz Cortex-A720 & 2x3.0 GHz Cortex-A720 & 2x2.3 GHz Cortex-A520
GPU     | Adreno 750
Memory  | 12 GB RAM
Shipped Android Version | 14.0
Storage | 256/512 GB
Battery | Li-Ion 5000 mAh, non removable
Display | 1080 x 2340 pixels, 19.5:9 ratio, 6.50 inches, LTPO OLED, 120Hz, HDR BT.2020

## Device picture

![Xperia 1 VI](https://sony.scene7.com/is/image/sonyglobalsolutions/3075_overview5-M?$largeImageMobile$)

## Features

Works:

- [X] ADB
- [X] Backup
- [X] Brightness
- [X] Decryption
- [X] Display / Touch
- [X] MTP
- [X] Torch / Flashlight
- [X] USB OTG / microSD
- [X] Vibrator

Untested:

- [ ] Flashing
- [ ] Restore
- [ ] Sideload
- [ ] OrangeFox addon menus (Magisk, KernelSU modules, Fox addons)

## To use it

```
fastboot flash recovery recovery.img
```
