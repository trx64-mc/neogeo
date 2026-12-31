# SNK Neo Geo

The SNK Neo Geo for TRX64U MultiCore on the C64 Ultimate and the Ultimate 64 Elite II (XC7A50T or XC7A100T).

| Core | Folder | Version |
|---|---|---|
| SNK Neo Geo | `cores/neogeo/` | 0.4.0 |

Each core is a large core: its own bitstream, its own `.cor`, its own app. State in the registry: experimental.

Games as `.neo` files.

## New in 0.4.0

- **The LEDs of the case** show what you choose in the host's F8 (MultiCore 0.4.1).
- **Sound on the optical S/PDIF output.**
- **A steadier picture for capture devices**: the sync of the picture is corrected. The pause after a change of the picture and the time of the question follow the host's `Sync pause` and `Confirm time` (MultiCore 0.4.1).
- **Known ROM dumps are recognised** by their checksum: the menu can name the version of a ROM file, and the host's ROM import finds a known dump under another name. Any other file is taken as before.
- Built with SDK 0.11.0.

## New in 0.3.0

- **For both FPGAs**: a release holds one file for a board with the XC7A50T (`neogeo.cor`) and one for a board with the XC7A100T (`neogeo_100T.cor`), with the same version. F8 System of host 0.4.0 shows the board's FPGA. On the card the name is always `neogeo.cor`.
- **`Reset` and `Restart Core`** are the first two rows of F1. `Reset` resets the machine. `Restart Core` starts the core completely new, as from the host's menu: the core, the ROMs and the settings. The files in the media slots stay in. This needs MultiCore 0.4.0; an older host loads the ROMs again and resets the machine. The row `Restart core` in F8 is gone.
- **A web page for the running core**: open the board's address in a browser and enter the PIN of the host's page. The page shows the core's menu, media and settings. The PIN and the access key for scripts are the host's, one for all cores built with this change; host 0.4.0 sets them (F8, tab Network).
- **One MultiCore folder**: the core finds the library of the network drives in the MultiCore folder of host 0.4.0, no longer only in the flash.

## ROMs

No BIOS and no game is in this repository or in a `.cor`. The core reads the BIOS files from its ROM folder; the menu names a missing one.

## Get it

Install from the host menu (F5 Download) once the core is in the [registry](https://github.com/trx64-mc/registry), or take the `.cor` of a
[release](https://github.com/trx64-mc/neogeo/releases) and copy it to `cores/` on the USB stick or the SD card. `manifest.json` and `SHA256SUMS` beside it give its SHA-256.

## Build

[BUILD.md](BUILD.md). Everything the bitstream is built from is in this repository.

## Issues and changes

Report problems with this core in the [issues of TRX64U MultiCore](https://github.com/Jondalar/TRX64U-MultiCore/issues), not in this repository. [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

GPL-3.0 ([LICENSE](LICENSE)). Files copied from elsewhere keep their own notices ([LICENSING.md](LICENSING.md), [PROVENANCE.md](PROVENANCE.md)).
