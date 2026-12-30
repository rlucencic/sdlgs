# sdlgs to-do

## Roadmap (2026-12-30)

- [x] Add ROM 01 option (for 1987–88 ProDOS 16 software compatibility). (Done 2026-12-30: `gs_config_t.rom_banks` in `esp32gs` maps 128 KB ROM 01 into `$FE-$FF` with `clem_mmio_init(..., 2)`; `ROM` choice `ROM 03` / `ROM 01` loading `gs_rom3.rom` / `gs_rom1.rom` in `sdlgs`.)
- [x] Add second 3.5" and 5.25" drives. (Done 2026-12-30: `GS_DRIVE_35_2` / `GS_DRIVE_525_2` wired to Clemens's `kClemensDrive_3_5_D2` / `kClemensDrive_5_25_D2` with lazy nibble-buffer allocation in `esp32gs`, exposed as `3.5" 2` and `5.25" 2` in `sdlgs`.)
- [x] Add writable `.woz` and `.nib` disk support. (Done 2026-12-30: `.woz` write-back via `clem_woz_serialize()` honoring `CLEM_WOZ_IMAGE_WRITE_PROTECT` and readable/writable 232,960-byte 5.25" `.nib` images in `esp32gs/storage.c` and `sdlgs`.)
- [x] Add serial / MIDI over TCP. (Done 2026-12-30: Z8530 SCC TX/RX hooks in `esp32gs` wired to TCP `127.0.0.1:2330` for Channel B Modem/serial and `127.0.0.1:2334` for Channel A Printer/MIDI in `sdlgs`.)
