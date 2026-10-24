# Screens and videos

All images are native 640×480 renders of the installer or frontend. Game and cartridge-art illustrations are included as examples; capacities, network addresses and service readings are illustrative. No ROMs or saves are bundled. See [media provenance](https://github.com/mriverodorta/slot-rg353v/wiki/Media-Production).

## Animations

![Setup walkthrough](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/media/setup-walkthrough.gif)

Setup interface demonstration with condensed installation progress.

![Boot to shelf](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/media/boot-to-shelf.gif)

Replay of an earlier boot's captured percentage changes and presentation timing. Current measurements are about **4.2–4.3 s from eMMC** and **5.2 s from the tested TF1 microSD**, measured from Linux entry to shelf; SD timing varies with card speed and quality. [Current timings and recovery](https://github.com/mriverodorta/slot-rg353v/wiki/Boot-and-Recovery#latest-controlled-restarts).

![Feature tour](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/media/feature-tour.gif)

Real games/art rendered by the frontend, plus connection and Gallery examples. GBA uses Perfect + Shimmerless.

## Installation steps

Follow the [installation walkthrough](https://github.com/mriverodorta/slot-rg353v/wiki/Installation) for the sequence and safety checks. These cover both destinations and the alternate warnings.

<details><summary>Destination sd</summary>

![Destination sd](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/01-destination-sd.png)

</details>

<details><summary>Destination emmc</summary>

![Destination emmc](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/02-destination-emmc.png)

</details>

<details><summary>Preset minimal</summary>

![Preset minimal](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/03-preset-minimal.png)

</details>

<details><summary>Preset recommended</summary>

![Preset recommended](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/04-preset-recommended.png)

</details>

<details><summary>Preset custom</summary>

![Preset custom](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/05-preset-custom.png)

</details>

<details><summary>Preset full</summary>

![Preset full](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/05-preset-full.png)

</details>

<details><summary>Features emulators</summary>

![Features emulators](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/06-features-emulators.png)

</details>

<details><summary>Features continue</summary>

![Features continue](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/07-features-continue.png)

</details>

<details><summary>Review top</summary>

![Review top](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/08-review-top.png)

</details>

<details><summary>Review bottom</summary>

![Review bottom](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/09-review-bottom.png)

</details>

<details><summary>Confirm sd</summary>

![Confirm sd](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/10-confirm-sd.png)

</details>

<details><summary>Confirm sd selected</summary>

![Confirm sd selected](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/11-confirm-sd-selected.png)

</details>

<details><summary>Complete sd</summary>

![Complete sd](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/12-complete-sd.png)

</details>

<details><summary>Confirm emmc</summary>

![Confirm emmc](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/13-confirm-emmc.png)

</details>

<details><summary>Complete emmc</summary>

![Complete emmc](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/14-complete-emmc.png)

</details>

<details><summary>No transfer warning</summary>

![No transfer warning](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/15-no-transfer-warning.png)

</details>

<details><summary>No emulator warning</summary>

![No emulator warning](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/16-no-emulator-warning.png)

</details>

<details><summary>Setup error</summary>

![Setup error](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/17-setup-error.png)

</details>

## Feature explanations

In Custom setup, highlight a feature and press Y to open its explanation; B closes it. These descriptions and labels come from the same module catalog as the installer.

<details><summary>mGBA (GB / GBC / GBA)</summary>

Play Game Boy, Game Boy Color and Game Boy Advance games. Recommended default emulator. Select at least one emulator.

![mGBA (GB / GBC / GBA) explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-emulator-mgba.png)

</details>

<details><summary>gpSP (GBA)</summary>

An alternative emulator for Game Boy Advance games only. Without mGBA, Game Boy and Game Boy Color systems are hidden.

![gpSP (GBA) explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-emulator-gpsp.png)

</details>

<details><summary>Wi-Fi</summary>

Connect to wireless networks for transfers and online features. Normally starts off each boot; enable it when needed.

![Wi-Fi explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-wifi.png)

</details>

<details><summary>SSH</summary>

Control the handheld from a computer using a terminal. Needs Wi-Fi or USB Networking. Remembers your SSH switch within the current boot when a connection returns.

![SSH explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-ssh.png)

</details>

<details><summary>File Sharing (SMB)</summary>

Copy games and saves using your computer's file manager over the network. Needs Wi-Fi or USB Networking.

![File Sharing (SMB) explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-sharing.png)

</details>

<details><summary>USB Storage</summary>

Show the games partition as a USB drive on your computer. Safely eject it before returning to Slot.

![USB Storage explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-usb-storage.png)

</details>

<details><summary>USB Networking</summary>

Connect by USB to Windows 11, macOS or Linux. Add SSH or File Sharing for access. Internet via USB also needs sharing enabled on the computer.

![USB Networking explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-usb-network.png)

</details>

<details><summary>Games from TF1 / TF2</summary>

Play from TF1 or TF2; inserted cards appear automatically on the shelf. Choose System or Game storage for saves and states. Use the Slot folder layout.

![Games from TF1 / TF2 explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-external-sd.png)

</details>

<details><summary>Enhanced Audio</summary>

Optional 48 kHz resampling. Adds an Audio setting, initially Off. Uses a little more CPU. Changes apply the next time you open a game.

![Enhanced Audio explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-enhanced-audio.png)

</details>

<details><summary>Shaders and Color Filters</summary>

Choose per-console shaders, color correction and frame blending. Some effects use more CPU or GPU power.

![Shaders and Color Filters explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-filters.png)

</details>

<details><summary>Console Overlays</summary>

Add console borders around the game, including Slot and Perfect styles. Available styles depend on the system.

![Console Overlays explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-overlays.png)

</details>

<details><summary>Frame Counter</summary>

Show a small frame-rate number while playing. Toggle it with Select + X.

![Frame Counter explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-frame-counter.png)

</details>

<details><summary>Screenshots</summary>

Capture games with Select + Start. Configure shaders, screen filters and overlays in System. Copy PNG images from Screenshots using a card reader or USB Storage; Gallery is optional.

![Screenshots explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-screenshots.png)

</details>

<details><summary>Gallery</summary>

Browse screenshots on the handheld. Sort by game, date or platform, view full screen and delete images with confirmation. Screenshots capture is a separate optional feature.

![Gallery explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-gallery.png)

</details>

<details><summary>Rewind</summary>

Move backward through recent gameplay by holding L2. Uses extra memory and processing while recording.

![Rewind explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-rewind.png)

</details>

<details><summary>Run-Ahead</summary>

Reduce input delay in GBA games using mGBA. Uses more CPU and can reduce speed in demanding games. Unavailable with gpSP only.

![Run-Ahead explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-runahead.png)

</details>

<details><summary>Automatic Network Time</summary>

Set the clock from the internet using Wi-Fi or Internet via USB. USB needs internet sharing on the computer. Manual clock setting stays available.

![Automatic Network Time explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-network-time.png)

</details>

<details><summary>OTA Updates</summary>

Download small signed updates in order, continuing after restarts. Preserves installed features and a rollback version. Needs internet access.

![OTA Updates explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-updates.png)

</details>

<details><summary>Diagnostics</summary>

View available RAM, temperature, storage, versions and service status. Readings refresh while Diagnostics is open.

![Diagnostics explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-diagnostics.png)

</details>

<details><summary>SD Storage Check / Repair</summary>

Manually check or repair SD games storage. Repair needs confirmation and changes filesystem metadata. Back up first. Internal eMMC and system partitions stay protected.

![SD Storage Check / Repair explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-storage-tools.png)

</details>

<details><summary>Schedutil Governor</summary>

Add a System switch for an alternative CPU power policy. Initially Off: ondemand 20 ms stays the default. Battery savings vary by game. CPU speed limits stay unchanged.

![Schedutil Governor explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-schedutil-governor.png)

</details>

<details><summary>Development Profilers</summary>

Add boot-timing and process-usage tools for development. Recording is enabled separately when investigating an issue.

![Development Profilers explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-profilers.png)

</details>

<details><summary>Developer Mode</summary>

Add a Developer Mode switch that keeps network access and SSH available across restarts. Requires SSH and Wi-Fi or USB Networking.

![Developer Mode explanation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/setup/info-developer.png)

</details>

## Installed settings and features

The reference uses all modules. Your installation hides omitted capabilities; [the menu map](https://github.com/mriverodorta/slot-rg353v/wiki/Menus) explains where they belong. Expand a screen to view it at native resolution.

<details><summary>About</summary>

![About](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/about.png)

</details>

<details><summary>Appearance</summary>

![Appearance](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/appearance.png)

</details>

<details><summary>Audio</summary>

![Audio](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/audio.png)

</details>

<details><summary>First-run date and time</summary>

![First-run date and time](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/clock-setup.png)

</details>

<details><summary>Connections</summary>

![Connections](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/connections.png)

</details>

<details><summary>Content</summary>

![Content](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/content.png)

</details>

<details><summary>Controls game</summary>

![Controls game](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/controls-game.png)

</details>

<details><summary>Controls recording</summary>

![Controls recording](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/controls-recording.png)

</details>

<details><summary>Controls shelf</summary>

![Controls shelf](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/controls-shelf.png)

</details>

<details><summary>Controls shortcuts</summary>

![Controls shortcuts](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/controls-shortcuts.png)

</details>

<details><summary>Controls</summary>

![Controls](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/controls.png)

</details>

<details><summary>Cpu governor on</summary>

![Cpu governor on](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/cpu-governor-on.png)

</details>

<details><summary>Cpu governor</summary>

![Cpu governor](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/cpu-governor.png)

</details>

<details><summary>Date time</summary>

![Date time](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/date-time.png)

</details>

<details><summary>Diagnostics services</summary>

![Diagnostics services](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/diagnostics-services.png)

</details>

<details><summary>Diagnostics versions</summary>

![Diagnostics versions](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/diagnostics-versions.png)

</details>

<details><summary>Diagnostics</summary>

![Diagnostics](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/diagnostics.png)

</details>

<details><summary>Favorites shelf</summary>

![Favorites shelf](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/favorites.png)

</details>

<details><summary>Feature restrictions, in-game changes</summary>

![Feature restrictions, in-game changes](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/features-in-game.png)

</details>

<details><summary>Features</summary>

![Features](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/features.png)

</details>

<details><summary>File sharing</summary>

![File sharing](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/file-sharing.png)

</details>

<details><summary>Screenshot deletion confirmation</summary>

![Screenshot deletion confirmation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/gallery-delete.png)

</details>

<details><summary>Gallery sorted by date</summary>

![Gallery sorted by date](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/gallery-grid-date.png)

</details>

<details><summary>Gallery sorted by game</summary>

![Gallery sorted by game](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/gallery-grid-game.png)

</details>

<details><summary>Gallery sorted by platform</summary>

![Gallery sorted by platform](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/gallery-grid-platform.png)

</details>

<details><summary>Full-screen image after legends fade</summary>

![Full-screen image after legends fade](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/gallery-image-hidden.png)

</details>

<details><summary>Full-screen image with legends</summary>

![Full-screen image with legends](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/gallery-image.png)

</details>

<details><summary>Golden Sun: The Lost Age battle</summary>

![Golden Sun: The Lost Age battle](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/game-golden-sun-battle.png)

</details>

<details><summary>Metroid Fusion</summary>

![Metroid Fusion](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/game-metroid-fusion.png)

</details>

<details><summary>Zelda with Perfect overlay and Shimmerless</summary>

![Zelda with Perfect overlay and Shimmerless](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/game-slot-overlay.png)

</details>

<details><summary>Zelda: Link’s Awakening</summary>

![Zelda: Link’s Awakening](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/game-zelda-gb.png)

</details>

<details><summary>Zelda: Link’s Awakening DX</summary>

![Zelda: Link’s Awakening DX](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/game-zelda-gbc.png)

</details>

<details><summary>Zelda: A Link to the Past</summary>

![Zelda: A Link to the Past](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/game-zelda.png)

</details>

<details><summary>Gameplay preferences</summary>

![Gameplay preferences](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/game.png)

</details>

<details><summary>Help</summary>

![Help](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/help.png)

</details>

<details><summary>Info enhanced audio hint</summary>

![Info enhanced audio hint](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-enhanced-audio-hint.png)

</details>

<details><summary>Info enhanced audio</summary>

![Info enhanced audio](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-enhanced-audio.png)

</details>

<details><summary>Info governor hint</summary>

![Info governor hint](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-governor-hint.png)

</details>

<details><summary>Info governor</summary>

![Info governor](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-governor.png)

</details>

<details><summary>Info in game shaders hint</summary>

![Info in game shaders hint](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-in-game-shaders-hint.png)

</details>

<details><summary>Info in game shaders</summary>

![Info in game shaders](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-in-game-shaders.png)

</details>

<details><summary>Info overlay style hint</summary>

![Info overlay style hint](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-overlay-style-hint.png)

</details>

<details><summary>Info overlay style</summary>

![Info overlay style](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-overlay-style.png)

</details>

<details><summary>Info paused game</summary>

![Info paused game](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-paused-game.png)

</details>

<details><summary>Info run ahead hint</summary>

![Info run ahead hint](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-run-ahead-hint.png)

</details>

<details><summary>Info run ahead</summary>

![Info run ahead](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-run-ahead.png)

</details>

<details><summary>Info save location</summary>

![Info save location](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-save-location.png)

</details>

<details><summary>Info usb network hint</summary>

![Info usb network hint](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-usb-network-hint.png)

</details>

<details><summary>Info usb network</summary>

![Info usb network](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/info-usb-network.png)

</details>

<details><summary>Overlays</summary>

![Overlays](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/overlays.png)

</details>

<details><summary>Pause</summary>

![Pause](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/pause.png)

</details>

<details><summary>Power menu while a game remains inserted</summary>

![Power menu while a game remains inserted](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/power-menu-game.png)

</details>

<details><summary>GB screen preferences</summary>

![GB screen preferences](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/screen-gb.png)

</details>

<details><summary>GBA screen preferences</summary>

![GBA screen preferences](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/screen-gba.png)

</details>

<details><summary>GBC screen preferences</summary>

![GBC screen preferences](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/screen-gbc.png)

</details>

<details><summary>Screen</summary>

![Screen](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/screen.png)

</details>

<details><summary>Screenshots</summary>

![Screenshots](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/screenshots.png)

</details>

<details><summary>Settings, Gallery and Help</summary>

![Settings, Gallery and Help](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/settings-gallery.png)

</details>

<details><summary>Settings, first page</summary>

![Settings, first page](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/settings.png)

</details>

<details><summary>Cartridge shelf</summary>

![Cartridge shelf](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/shelf.png)

</details>

<details><summary>Ssh set password</summary>

![Ssh set password](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/ssh-set-password.png)

</details>

<details><summary>Ssh</summary>

![Ssh](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/ssh.png)

</details>

<details><summary>State deletion confirmation</summary>

![State deletion confirmation](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/states-delete.png)

</details>

<details><summary>Manual state browser</summary>

![Manual state browser](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/states.png)

</details>

<details><summary>Storage eject</summary>

![Storage eject](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/storage-eject.png)

</details>

<details><summary>Save location: Game</summary>

![Save location: Game](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/storage-game.png)

</details>

<details><summary>Save location: System</summary>

![Save location: System](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/storage-system.png)

</details>

<details><summary>Storage: removable cards and progress policy</summary>

![Storage: removable cards and progress policy](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/storage-top.png)

</details>

<details><summary>Storage</summary>

![Storage](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/storage.png)

</details>

<details><summary>System, lower entries</summary>

![System, lower entries](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/system-bottom.png)

</details>

<details><summary>System</summary>

![System](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/system.png)

</details>

<details><summary>Updates complete</summary>

![Updates complete](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/updates-complete.png)

</details>

<details><summary>Updates resume</summary>

![Updates resume](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/updates-resume.png)

</details>

<details><summary>Updates startup check</summary>

![Updates startup check](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/updates-startup-check.png)

</details>

<details><summary>Updates waiting internet</summary>

![Updates waiting internet](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/updates-waiting-internet.png)

</details>

<details><summary>Updates</summary>

![Updates](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/updates.png)

</details>

<details><summary>Usb network</summary>

![Usb network](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/usb-network.png)

</details>

<details><summary>USB Storage, shared with computer</summary>

![USB Storage, shared with computer](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/usb-storage-connected.png)

</details>

<details><summary>USB Storage, waiting for computer</summary>

![USB Storage, waiting for computer](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/usb-storage-waiting.png)

</details>

<details><summary>Usb storage</summary>

![Usb storage](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/usb-storage.png)

</details>

<details><summary>Usb</summary>

![Usb](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/usb.png)

</details>

<details><summary>Wifi networks</summary>

![Wifi networks](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/wifi-networks.png)

</details>

<details><summary>Wifi password</summary>

![Wifi password](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/wifi-password.png)

</details>

<details><summary>Wifi status</summary>

![Wifi status](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/wifi-status.png)

</details>

<details><summary>Wifi</summary>

![Wifi](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/wifi.png)

</details>

## Setup selection and progress reference

The remaining captures show each feature group, selection example, preset review, scrolled review/completion and progress stage. The working-dot phases are animation frames, not separate user actions.

- [Complete 05](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/complete-05.png)
- [Complete 10](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/complete-10.png)
- [Features emulator mgba](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/features-emulator-mgba.png)
- [Features enhanced audio](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/features-enhanced-audio.png)
- [Features network time](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/features-network-time.png)
- [Features wifi](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/features-wifi.png)
- [Progress 005 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-005-1.png)
- [Progress 020 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-020-1.png)
- [Progress 045 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-045-1.png)
- [Progress 075 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-075-1.png)
- [Progress 078 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-078-1.png)
- [Progress 088 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-088-1.png)
- [Progress 096 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-096-1.png)
- [Progress 100 1](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/progress-100-1.png)
- [Review 05](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/review-05.png)
- [Review 10](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/review-10.png)
- [Review 15](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/review-15.png)
- [Review 17](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/review-17.png)
- [Review full](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/review-full.png)
- [Review minimal](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/review-minimal.png)
- [Review recommended](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/review-recommended.png)
- [Select gallery](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/select-gallery.png)
- [Select screenshots](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/select-screenshots.png)
- [Select usb network](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/select-usb-network.png)
- [Select wifi](https://github.com/mriverodorta/slot-rg353v/blob/3e67f82/wiki/images/setup/select-wifi.png)

[Guide home](https://github.com/mriverodorta/slot-rg353v/wiki/Home) · [Reproduce the media](https://github.com/mriverodorta/slot-rg353v/wiki/Media-Production)

<details><summary>SD card scan feedback</summary>

![Scanning SD card for games](https://raw.githubusercontent.com/mriverodorta/slot-rg353v/3e67f82/wiki/images/features/sd-scanning.png)

Native 640×480 frontend preview using illustrative cartridge artwork. Insertion feedback occupies the game/console name area and fades after discovery.

</details>
