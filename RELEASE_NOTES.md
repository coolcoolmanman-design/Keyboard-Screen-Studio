# v1.1.3

Fork release for the Linx68 keyboard's upgraded firmware.

## Changes

- Adapt image pushes from old `POST /image/upload` to upgraded firmware `POST /upload`.
- Update Windows + Mac clients and smoke tests.
- Keep PC-rendered JPEG + real-data model for KSS.
- CI: restore macOS project before reference build; enable `linx68-latest-firmware`; `workflow_dispatch`.
- See `FORK_NOTES.md`.

## Firmware notes

- New firmware image API: `POST /upload`, JPG/PNG raw bytes, suggested 142x428, <=4MB, overwrites previous.
- `/set` brightness/sleep remains.
- `/elf` exists for separate Linx mini-app ELF upload; not used by this KSS image-push release.
- Real time/weather/music/CPU data remains PC-rendered for KSS; not available inside mini-app ELF without firmware APIs.
