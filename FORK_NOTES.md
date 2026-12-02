# Fork notes: Linx68 latest firmware

This is a local fork of `zcat95/Keyboard-Screen-Studio` (`upstream` remote keeps
original URL), branch `linx68-latest-firmware`, adapted for the keyboard's
upgraded firmware.

## Change

The keyboard's upgraded image API no longer accepts `POST /image/upload`.
Original KSS hardcoded `http://<IP>/image/upload` in Windows + Mac apps.
This fork uses **`POST /upload`** everywhere for image pushes.

- Image API on device `GET /upload` shows a page documenting `POST /upload`.
- Success is `200 Upload success`.
- `Content-Type: image/jpeg`, raw JPEG bytes, device suggests 142x428, ≤4MB,
  each push overwrites the previous image.
- Updated source + smoke tests.

## Firmware endpoints observed

- `POST /upload` image
- `GET /set`, `POST /set` JSON `{br,sleep}` (brightness 0..4, sleep minutes 0..1440)
- `POST /elf` ELF upload for Linx mini apps; `Name` header required; `200 ELF upload success`
- Old `POST /image/upload` returns 404 / connection close
- No web delete app endpoint, no reset endpoint, no USB mass-storage SD, no serial logs

## Build

No .NET SDK is installed in this environment. Patch only; verify with:

```powershell
winget install -e --id Microsoft.DotNet.SDK.9 --accept-package-agreements --accept-source-agreements
dotnet restore KeyboardScreenStudio.sln
dotnet build src/KeyboardScreen.App.Avalonia/KeyboardScreen.App.Avalonia.csproj -c Release
dotnet run --project tests/KeyboardScreen.SmokeTests/KeyboardScreen.SmokeTests.csproj -c Release
```

## Real data note

KSS real-data themes are rendered on PC and pushed as images; this fork keeps
that model. Separate LVGL mini apps cannot fetch weather/music/CPU or real time
without firmware-exported APIs.
