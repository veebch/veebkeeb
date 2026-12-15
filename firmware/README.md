# Firmware

A hex image to use [VIAL](https://get.vial.today/''), "Vial is a feature-rich open-source cross-platform (Windows, Linux and Mac) GUI and a QMK fork for configuring your keyboard in real time". 

## Flashing new firmware to your veeb keeb

You'll need the firmware file (`veebkeeb-vial.hex`) and a USB cable.

### 1. Save your layout (ignore if you're not already using VIAL)

If you've customised your keymap, open Vial and use **File > Save current layout** first. You can load it back after flashing.

### 2. Put the keyboard into bootloader mode

Unplug the keyboard. Hold down the top left key and plug it back in while still holding it. The keyboard will stop typing; that means it's ready.


### 3. Flash the file

**Windows or macOS:** download [QMK Toolbox](https://github.com/qmk/qmk_toolbox/releases), open `veebkeeb-vial.hex`, check the MCU is set to `atmega32u4`, and click **Flash**. Toolbox should say "DFU device connected" before you click.

**Linux:** install `dfu-programmer` from your package manager, then run:

```sh
dfu-programmer atmega32u4 erase --force
dfu-programmer atmega32u4 flash --force veebkeeb-vial.hex
dfu-programmer atmega32u4 reset
```


