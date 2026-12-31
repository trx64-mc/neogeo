# Provenance of SNK Neo Geo

| Path | Source |
|---|---|
| `cores/neogeo/` | [Jondalar/TRX64U-MultiCore](https://github.com/Jondalar/TRX64U-MultiCore) `cores/neogeo/` at commit `c086d4d7ab228ed04f967a069b6d9f789346a93e`: a plain copy, the history stays there. Written here: `core.toml`, `build.tcl`, `stage.toml`, `trx64.sources.toml`. Not taken: `mono/core.toml`, `mono/build.sh`, `mono/reports/` |
| `cores/common`, `tools/vivado_lib.tcl`, `vendor/gideon`, `vendor/icepi` | the files the cores' builds read there, same paths, same commit |
| `tools/check_neogeo_tree.py`, `tools/neogeo_ddrcheck.py`, `tools/neogeo_fix.py`, `tools/neogeo_layout.py`, `tools/neogeo_sprites.py`, `tools/vendor_neogeo.sh` | the core's generators and helpers, same paths, same commit |
| `ci/`, `.github/`, `tools/` (the rest), `tests/`, `runners/`, `vivado/`, `docs/upstream/` | [trx64-mc/core-example](https://github.com/trx64-mc/core-example) `ab7db40`, changed to build from this repository's own files; a folder with a `FROM` names its older source |
| `contract/` | the port list of the host top from [trx64-mc/sdk-foundation](https://github.com/trx64-mc/sdk-foundation) |
| the SDK, the build and emulator images | not in git: `sdk.pin` and `ci/images.env` name them by digest |

Files that equal a file of the foundation's kit are listed in `trx64.sources.toml` and `cores/<id>/trx64.sources.toml` with the block, the original path
and its SHA-256 (kit-0.1.0; the blocks `host-platform/large-core-host` and `host-platform/sd-slow`, the SD card port: kit-0.3.0). `trx64mc-cli outdated` compares them with newer kits.

## Notices of the third-party files

- [cores/neogeo/mono/host/hdmi_enc/LICENSE-APACHE](cores/neogeo/mono/host/hdmi_enc/LICENSE-APACHE)
- [cores/neogeo/mono/host/hdmi_enc/LICENSE-MIT](cores/neogeo/mono/host/hdmi_enc/LICENSE-MIT)
- [cores/neogeo/rtl/LICENSE](cores/neogeo/rtl/LICENSE)
- [cores/neogeo/rtl/NOTICE](cores/neogeo/rtl/NOTICE)
- [cores/neogeo/rtl/jt12/LICENSE](cores/neogeo/rtl/jt12/LICENSE)
- [cores/neogeo/rtl/jt49/LICENSE](cores/neogeo/rtl/jt49/LICENSE)
- [vendor/gideon/LICENSE.txt](vendor/gideon/LICENSE.txt)
- [vendor/gideon/VENDOR.md](vendor/gideon/VENDOR.md)
- [vendor/icepi/LICENSE](vendor/icepi/LICENSE)
- [vendor/icepi/ORIGIN.md](vendor/icepi/ORIGIN.md)
- [vendor/icepi/hdmi/LICENSE-APACHE](vendor/icepi/hdmi/LICENSE-APACHE)
- [vendor/icepi/hdmi/LICENSE-MIT](vendor/icepi/hdmi/LICENSE-MIT)
