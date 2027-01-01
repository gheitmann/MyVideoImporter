# MyVideoImporter

## Original project

- Original repository: https://github.com/andrewjswan/mediaportal-myvideo-importer
- Original author(s): andrewjswan
- Licence: GNU General Public License v3.0 (see LICENSE).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

MyVideoImporter plugin for MediaPortal 1.39 (x86 and x64).

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly is
AnyCPU, so the same DLL runs in both clients.

## Installation

Ready-made package: `dist/MyVideoImporter-1.2.2.0.mpe1` - install it from MediaPortal Configuration via
*Extensions -> File -> Install package*.

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (`C:\Program Files\Team MediaPortal\MediaPortal` for the 64-bit
client, the x86 installation path for the 32-bit client).

```
msbuild MyVideoImporter/MyVideoImporter.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* builds against MediaPortal 1.39 (Release) with 0 errors
* plugin window/assembly verified in the MediaPortal 1.39 test client
* package passes release preflight and smoke test

Origin and licence: see `NOTICE.md`.

## Skins

The package ships only the plugin payload and no `%Skin%` files. The maintained
MediaPortal 1.39 skins carry this plugin's layouts and media.

## Changes

### 1.2.2.0 (2026-12-26)

- The window class overrides `GetModuleName()`, so MediaPortal no longer
  resolves the missing language string 199555 (`#currentmodule` lookup) when
  the plugin window opens.

<!-- final-verification-screenshots -->
## Screenshots

Curated fullscreen screenshots from the MediaPortal 1.39 end-to-end verification (MyVideoImporter, x64, 1920x1080, seeded test data):

| Skin | View | Screenshot |
| --- | --- | --- |
| Apollo | Interaction state | ![MyVideoImporter - Apollo - Interaction state](docs/screenshots/x64-Apollo-interact-02.png) |
| Apollo | Main window | ![MyVideoImporter - Apollo - Main window](docs/screenshots/x64-Apollo-main-01.png) |
| Ares | Interaction state | ![MyVideoImporter - Ares - Interaction state](docs/screenshots/x64-Ares-interact-02.png) |
| Ares | Main window | ![MyVideoImporter - Ares - Main window](docs/screenshots/x64-Ares-main-01.png) |
