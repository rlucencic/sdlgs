# sdlgs to-do

## Roadmap (2026-12-30)

- [x] Add ROM 01 option (for 1987–88 ProDOS 16 software compatibility). (Done 2026-12-30: `gs_config_t.rom_banks` in `esp32gs` maps 128 KB ROM 01 into `$FE-$FF` with `clem_mmio_init(..., 2)`; `ROM` choice `ROM 03` / `ROM 01` loading `gs_rom3.rom` / `gs_rom1.rom` in `sdlgs`.)
- [ ] Add second 3.5" and 5.25" drives.
- [ ] Add writable `.woz` and `.nib` disk support.
- [ ] Add serial / MIDI over TCP.
