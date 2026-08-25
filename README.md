# Guardian-K61FW Releases

Public binary releases of Guardian-K61FW for the Baofeng UV-K61 handheld radio.

## Compatibility warning

Version 1.2 provides two separate firmware images. Use the `FD6818.bin` image only with **CHIPID `0x4819`** and the `FD6818B.bin` image only with **CHIPID `0x4829`**. The images are not interchangeable. Version 1.2 detects a wrong image at startup and keeps the RF path locked, but you should still back up the original firmware and SPI flash before flashing.

## Guardian 1.2

The firmware provides `VOICE` / `DATA SAFE` profiles while retaining on-radio frequency, offset, power, band-lock and physical PTT control. Version 1.2 adds a Guardian startup screen, 10 Hz direct frequency entry, 0.5/1.0 kHz steps, and non-blocking UART control for reading or atomically setting VFO A and B from Guardian/AIOC. UART commands cannot key PTT.

FD6818 uses its vendor-documented direct baseband route; FD6818B uses its own experimental RX/TX audio-filter bypass.

Both images are compile-verified for `thumbv6m-none-eabi`. The FD6818B driver, its data path and TX power mapping still require RF bench characterization; verify actual power, deviation and occupied bandwidth on a dummy load or permitted test channel before normal use.

Download the `.bin` file and verify it against the accompanying `.sha256` file on the [Releases page](https://github.com/bubakbubak500/Guardian-K61FW-Releases/releases). Each binary release also includes the complete corresponding GPLv3 source archive built from the same tag.

Development repository: [bubakbubak500/Guardian-K61FW](https://github.com/bubakbubak500/Guardian-K61FW) (private). Public corresponding source is attached to each release.

Guardian-K61FW is derived from the GPLv3 [Aura firmware](https://github.com/sophiel-meow/bf-k61-firmware-aura).
