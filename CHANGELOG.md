# Changelog

All notable changes to NanoEmu, newest first. Each new capability visible inside the emulated iPod raises the minor version.

## [v1.3.0] - 2026-10-17

### Added
- Music import into the emulated iPod: **File > Import Music** (Cmd-I), or drop MP3 files on the window. NanoEmu restarts the iPod, then you tap **Import** in Nanosync. No real iPod or USB needed
- Imported files stay in the data folder (`Import/`, **File > Show Import Folder**) and return to the iPod at every start and reset
- A GL build of the NanoSync app (`apps/nanosync-gl`) is bundled with NanoEmu.app. It reads the iPod's serial and reloads the music library when the import ends
- Machine options `nanosync-app=` and `import-dir=` (`run.sh --nanosync-app`, `--import-dir`)

### Fixed
- Imported songs play right away: the library now uses the database format of firmware 1.1.2 (version 1109)
- The emulated iPod no longer freezes when the system asks for random numbers (hardware generator at `0x3c100000`)

## [v1.2.1] - 2026-10-15

### Added
- **NanoSync Mac**, an app that sends music to a real iPod nano 7G for the NanoSync homebrew app to add to the library
- MP3 files are copied as they are. M4A, AAC, WAV, AIFF, FLAC, OGG, Opus and WMA are converted to MP3 with ffmpeg, keeping tags and cover art
- Shows free space, songs waiting and the last NanoSync report, and warns when NanoSync is missing or in rehearsal mode
- Command line mode: `"NanoSync Mac.app/Contents/MacOS/NanoSyncMac" --cli FILES...`
- The `.dmg` contains both NanoEmu and NanoSync Mac

## [v1.2.0] - 2026-10-15

### Added
- **NanoEmu.app** for macOS, with the iPod drawn around the screen and clickable buttons
- Side panel with FPS, CPU and GPU clock and load, memory, temperature and rotation
- Menu bar with save states, speed, clock profiles, size, rotation and full screen
- Sound through CoreAudio, with mute
- Battery always full by default (`--battery-drain` to test power behaviour)
- The app opens on the first home page
- `.dmg` installer

### Fixed
- Short clicks on the buttons are always detected
- The window no longer captures the mouse pointer
- A large window no longer slows down the emulated iPod

## [v1.1.0] - 2026-10-14

### Added
- Alpha blending on the emulated GPU: transparent menus and touch controls in 3D apps

## [v1.0.0] - 2026-10-14

### Added
- 3D rendering on the emulated PowerVR MBX Lite: textures, depth and interface layers

## [v0.10.0] - 2026-10-14

### Added
- 3D homebrew apps run without crashing

### Fixed
- Album art in Now Playing

## [v0.9.0] - 2026-10-14

### Added
- Real MP3 decoding, with live playback (`--audio-play`) or recording (`--audio-out`)

## [v0.8.0] - 2026-10-14

### Added
- Audio hardware emulation: music playback runs and PCM can be written to a file

### Fixed
- Now Playing interface, using the resource partition from the stock firmware

## [v0.7.0] - 2026-10-14

### Added
- Save and load state, reset, rotate, pause, fast-forward, zoom and screenshots

## [v0.6.0] - 2026-10-14

### Added
- Boot with a copy of the real disk: homebrew apps and the music library work

## [v0.5.0] - 2026-10-14

### Added
- Live window over VNC (`run.sh --vnc N`, port 5900+N)
- Touch input with the mouse
- Home, Power and Play/Pause on the keyboard (`H`, `P`, `Space`)

## [v0.4.0] - 2026-10-14

### Added
- Real-time clock (`--rtc snapshot|host|<unix>`)

### Fixed
- Dark boxes behind the clock digits

## [v0.3.0] - 2026-10-14

### Added
- Battery, temperature and charger emulation

### Fixed
- Shutdown loop on the Low Battery screen

## [v0.2.0] - 2026-10-13

### Added
- Physical buttons. Home wakes the device and returns to the home screen

## [v0.1.0] - 2026-10-13

### Added
- First screen drawn by the iPod's system in emulation (240x432)
- Interrupts, timers, display and NAND flash emulation
- Capture apps: DumpROM and DumpRAM
