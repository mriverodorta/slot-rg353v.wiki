# Slot RG353V guide

This guide describes this project's RG353V firmware, not the original Slot build for other handhelds. Menu entries depend on the installed modules.

![The RG353V cartridge shelf](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/v0.1.0/wiki/images/features/shelf.png)

Start with the [illustrated installation walkthrough](https://github.com/mriverodorta/slot-rg353v/wiki/Installation), then [configure the handheld](https://github.com/mriverodorta/slot-rg353v/wiki/First-Run-and-Settings) and [add your games](https://github.com/mriverodorta/slot-rg353v/wiki/Adding-Games).

Current startup measurements are **about 4.2–4.3 s from internal eMMC**, or **about 5.2 s from the tested TF1 microSD**. SD results depend on card speed and quality. These timings measure Linux entry to the shelf; see the [runs and timing definitions](https://github.com/mriverodorta/slot-rg353v/wiki/Boot-and-Recovery#latest-controlled-restarts).

![Setup walkthrough](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/v0.1.0/wiki/media/setup-walkthrough.gif)

The walkthrough uses the actual installer renderer. Feature choices and installation progress are demonstrated; installation duration varies.

| Start here | Reference |
| --- | --- |
| [Install, expand and recover](https://github.com/mriverodorta/slot-rg353v/wiki/Installation) | SD versus eMMC, partition sizes, F boot and backups |
| [Setup presets and modules](https://github.com/mriverodorta/slot-rg353v/wiki/Setup-and-Modules) | What each optional feature adds or removes |
| [First run and settings](https://github.com/mriverodorta/slot-rg353v/wiki/First-Run-and-Settings) | Clock, wallpaper, sound, controls and offline startup |
| [Add games and manage storage](https://github.com/mriverodorta/slot-rg353v/wiki/Adding-Games) | Folder layout, external cards, safe removal and backups |
| [Controls](https://github.com/mriverodorta/slot-rg353v/wiki/Controls) | Shelf, games, shortcuts and remapping |
| [Menu reference](https://github.com/mriverodorta/slot-rg353v/wiki/Menus) | Where every group belongs |
| [Saves and states](https://github.com/mriverodorta/slot-rg353v/wiki/Saves-and-States) | Battery saves, resume, manual saves and recovery |
| [Screen and overlays](https://github.com/mriverodorta/slot-rg353v/wiki/Screen-and-Overlays) | Scaling, shaders, palettes and Perfect borders |
| [Gameplay and battery](https://github.com/mriverodorta/slot-rg353v/wiki/Gameplay-and-Battery) | Fast-forward, rewind, run-ahead, audio and power |
| [Startup and recovery](https://github.com/mriverodorta/slot-rg353v/wiki/Boot-and-Recovery) | Boot animation, timing definitions, sleep and F recovery |
| [Connections](https://github.com/mriverodorta/slot-rg353v/wiki/Connections) | Wi-Fi, USB networking, SSH, SMB and USB storage |
| [OTA updates](https://github.com/mriverodorta/slot-rg353v/wiki/OTA-Updates) | Small signed component updates, OS patches and rollback |
| [Screenshots and Gallery](https://github.com/mriverodorta/slot-rg353v/wiki/Screenshots-and-Gallery) | Capture options, sorting and deletion |
| [Maintenance and troubleshooting](https://github.com/mriverodorta/slot-rg353v/wiki/Troubleshooting) | Audio, sleep, storage checks and diagnostics |
| [Build from source](https://github.com/mriverodorta/slot-rg353v/wiki/Building) | Pins, device layer, caches and image composition |
| [Private development](https://github.com/mriverodorta/slot-rg353v/wiki/Development) | Personal Wi-Fi/public SSH key provisioning |
| [Release procedure](https://github.com/mriverodorta/slot-rg353v/wiki/Releasing) | Clean image, corresponding source and qualification |
| [All screens and media](https://github.com/mriverodorta/slot-rg353v/wiki/Screens-and-Media) | Setup pages, feature illustrations, GIFs and videos |

[Credits and licenses](https://github.com/mriverodorta/slot-rg353v/blob/v0.1.0/CREDITS.md) · [Contributing](https://github.com/mriverodorta/slot-rg353v/blob/v0.1.0/CONTRIBUTING.md) · [Project README](https://github.com/mriverodorta/slot-rg353v/blob/v0.1.0/README.md)

These files are the version-controlled user guide and can always be read alongside the code. The separate GitHub Wiki uses the same pages, with links rewritten for wiki navigation.

Screens are native **640×480** renders of the pinned frontend/device layer, using games and cartridge artwork from the owner's collection. Connection details and storage capacities are examples. No personal Wi-Fi credentials, SSH keys, ROMs, BIOS or save files are included. See [media provenance and reproduction](https://github.com/mriverodorta/slot-rg353v/wiki/Media-Production).
