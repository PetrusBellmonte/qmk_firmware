# QMK Firmware with Keychron adaptitions

This is a (current at the end of 2025) fork of [QMK](https://github.com/qmk/qmk_firmware) merged with the `wireless_playground` of  [Keychron QMK](https://github.com/Keychron/qmk_firmware/tree/wireless_playground).
This enables usage of modeln QMK features not available at the time Keychron forked of.

## Supported Keyboards
The branch works on the Keychron K3 Max (rgb & iso-layout), but should probably work with little adaptation on any Keyboard

## Changes
- The A9 pin used for the Bluetooth switch is always 0 due to VBUS shenanigans? The commit 86a3ed9baf621c19b72fdcd7429a88c9f3237a1f in Keychrons own chibios-repo fixes this but is years behind the current version. This just sets my fork of the uptodate OS with the fix.
- Copy the snled27351-spi driver from Keychron
- Copy the rgb-matrix-shutdown systems & timers for sooner timeout in wireless modes
- Adapting the keychron module to the newer qmk version


## Contribution
I will consider any pull request that aims at updating this project to new QMK or Keychron/wireless_playground versions or other matching Keyboards.
However, this project is not activly maintained or updated otherwise, unless I want or need it personally ;)
