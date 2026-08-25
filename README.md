# Guardian-K61FW Releases

Public binary releases of Guardian-K61FW for the Baofeng UV-K61 handheld radio.

## Compatibility warning

Version 1.0 supports only radios with the **FD6818 RFIC (`CHIPID 0x4819`)**. It is not compatible with FD6818B (`0x4829`). Back up the original firmware and SPI flash before flashing.

## Guardian 1.0 DATA SAFE

The firmware adds a persistent `VOICE` / `DATA SAFE` profile. DATA SAFE uses the FD6818 vendor-documented conservative 12.5 kHz transparent baseband route for an external AIOC modem while retaining on-radio frequency, offset, power, band-lock and physical PTT control.

The release is compile-verified for `thumbv6m-none-eabi`. The data path still requires RF bench characterization; verify deviation and occupied bandwidth on a dummy load or permitted test channel before normal use.

Download the `.bin` file and verify it against the accompanying `.sha256` file on the [Releases page](https://github.com/bubakbubak500/Guardian-K61FW-Releases/releases). Each binary release also includes the complete corresponding GPLv3 source archive built from the same tag.

Development repository: [bubakbubak500/Guardian-K61FW](https://github.com/bubakbubak500/Guardian-K61FW) (private). Public corresponding source is attached to each release.

Guardian-K61FW is derived from the GPLv3 [Aura firmware](https://github.com/sophiel-meow/bf-k61-firmware-aura).
