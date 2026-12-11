# ZSA ErgoDox EZ (STM32)

Port of the STM32-based ZSA ErgoDox EZ from [ZSA's QMK fork](https://github.com/zsa/qmk_firmware)
(branch `firmware25`, commit `8ba779f0b1e80795363d3be2d1ada32d73802165`), adapted to current
upstream QMK APIs. Upstream support was proposed in qmk/qmk_firmware#25059 and #26090, but
neither was merged.

## Supported hardware

Only the `stm32/base` variant is ported here: the STM32F303-based ErgoDox EZ "Base"/"Original"
(bootloader USB ID `3297:2002`, application USB ID `3297:2030`). The AVR (`m32u4`) and RGB
(`shine`/`glow`) variants from the fork are **not** included; use `keyboards/ergodox_ez` for
the AVR-based boards.

Adaptations made during the port:

- `bootmagic_lite()` override replaced with `bootmagic_should_reset()` (current bootmagic API),
  still accepting the bootmagic key on either half.
- Deprecated `setPin*`/`writePin*`/`readPin` GPIO macros replaced with `gpio_*` equivalents.
- `LED_LEVEL` / `TOGGLE_LAYER_COLOR` keycodes defined locally in `ergodox_ez.h` (in the fork
  they come from the `modules/zsa` submodule).
- `BOOTMAGIC_LITE_ROW_RIGHT`/`COLUMN_RIGHT` renamed to `BOOTMAGIC_ROW_RIGHT`/`COLUMN_RIGHT`.

## Build / flash

    qmk compile -kb zsa/ergodox_ez/stm32/base -km MatthewKandiah
    qmk flash -kb zsa/ergodox_ez/stm32/base -km MatthewKandiah

The application is linked at `0x08002000` (the ignition bootloader occupies the first 8 KB of
flash) and flashed with `dfu-util -d 3297:2002 -a 0 -s 0x08002000:leave`.

Enter the bootloader by holding the top-left key of either half while plugging in, or via the
`QK_BOOT` keycode. On Linux, dfu-util needs udev access to `3297:2002`, e.g.:

    SUBSYSTEMS=="usb", ATTRS{idVendor}=="3297", ATTRS{idProduct}=="2002", TAG+="uaccess"
