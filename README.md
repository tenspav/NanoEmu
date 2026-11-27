<p align="center">
  <img src="assets/icon-256.png" width="112" alt="NanoEmu icon">
</p>

<h1 align="center">NanoEmu</h1>

<p align="center">An emulator for the iPod nano 7th generation (2012), built on QEMU.</p>

<p align="center">
  <a href="https://github.com/tenspav/NanoEmu/releases/latest"><b>Download for macOS</b></a>
  &nbsp;·&nbsp; <a href="#getting-started">Getting started</a>
  &nbsp;·&nbsp; <a href="#controls">Controls</a>
  &nbsp;·&nbsp; <a href="#documentation">Documentation</a>
</p>

<p align="center">
  <img src="docs/images/nanoemu-macos.png" width="560" alt="NanoEmu running on macOS, with the iPod on the left and the status panel on the right">
</p>

NanoEmu runs the iPod's own software in a window on your computer. You tap the screen with the mouse, press the buttons from the keyboard and hear the sound through your speakers.

> **Before you download:** NanoEmu includes no Apple firmware. To run it you need an iPod nano 7G that can run homebrew apps, so you can capture its memory yourself. See [what you need](#what-you-need).

## What works

| | |
|---|---|
| **The iPod interface** | Home screen, Music, Settings and Bluetooth, with touch and all physical buttons |
| **Sound** | MP3 playback through your computer |
| **Music import** | Drop MP3 files on the window and add them to the emulated library |
| **Homebrew** | Apps from your disk image, including a Game Boy Advance emulator |
| **3D graphics** | The PowerVR MBX Lite GPU, reimplemented as [NanoGL](docs/NanoGL.md) |
| **Bluetooth gamepads** | Pairing and input from an emulated HID gamepad |
| **Emulator tools** | Save states, reset, pause, fast-forward, rotation, screenshots, clock profiles and a live status panel |

Still in progress: H.264 video decoding, booting without a device capture, and a Windows version.

<table align="center">
  <tr>
    <td align="center"><img src="docs/images/home-page1.png" width="170" alt="Home screen"><br>Home screen</td>
    <td align="center"><img src="docs/images/music-app-vnc.png" width="170" alt="Music app"><br>Music</td>
    <td align="center"><img src="docs/images/gba-pokemon.png" width="170" alt="Game Boy Advance game"><br>Homebrew game</td>
    <td align="center"><img src="docs/images/blocks-hud-blended.png" width="170" alt="3D game"><br>3D rendering</td>
  </tr>
</table>

## Getting started

### What you need

- A Mac with macOS 12 or later. Linux works when [built from source](#build-from-source).
- An iPod nano 7th generation that can run homebrew apps, used to make the capture.
- The capture files: a snapshot of the iPod's memory and, optionally, a copy of its disk.

> **Current limitation:** the app ships the resume files made for the development capture (`emulator/fixups/snap6-*`). A capture from another device may need its own matching files. Setup is not yet plug and play.

### 1. Install

1. Download the `.dmg` from the [latest release](https://github.com/tenspav/NanoEmu/releases/latest). Pick the file ending in `-intel.dmg` for an Intel Mac, and the other one for Apple Silicon.
2. Open it and drag **NanoEmu** to **Applications**.
3. The app is not notarized, so macOS blocks the first launch. Right-click it and choose **Open**. On newer macOS versions, go to **System Settings > Privacy & Security** and click **Open Anyway**.

### 2. Add your iPod data

Capture the files with the apps in [`probe/`](probe/), then place them here:

```
~/Library/Application Support/NanoEmu/
  snapshot/
    ram-full.bin     required
    iram.bin         required
    overlay.bin      required
    torn-map.bin     required
  ipod-disk.dd       optional: your apps and music (needed for music import)
  rsrc.img1          optional: interface images from the firmware
```

Keep these files private. They are a copy of your own device.

### 3. Open NanoEmu

The iPod appears on its home screen. If the snapshot is missing, the app tells you and offers to open the right folder.

## Controls

| iPod | Mouse | Keyboard |
|---|---|---|
| Touch screen | Click or drag | |
| Home | Home button | `H` or `Esc` |
| Sleep / Wake | Top button | `P` |
| Play / Pause | Side button | `Space` |
| Volume | Side buttons | `↑` `↓` |

| Emulator | Shortcut |
|---|---|
| Import music | `Cmd` `I` |
| Save / load state | `Cmd` `S` / `Cmd` `L` |
| Pause | `Cmd` `P` |
| Reset | `Cmd` `R` |
| Mute | `Shift` `Cmd` `M` |
| Rotate | `Cmd` `T` |
| Screenshot | `Cmd` `E` |
| Change clock profile | `Cmd` `K` |
| Show or hide the panel | `Cmd` `U` |
| Full screen | `Ctrl` `Cmd` `F` |

All settings are described in the [macOS guide](docs/MACOS.md).

## Add music

### To the emulator

This needs `ipod-disk.dd` in your data folder.

1. Choose **File > Import Music**, or drop MP3 files on the window.
2. Wait for the iPod to restart.
3. Open **Nanosync** on the home screen and tap **Import**.
4. Open **Music** and play your songs.

### To a real iPod

The Apple Silicon download also includes **NanoSync Mac**. Drop songs on it, connect the iPod by USB, click **Sync**, eject, then open **NanoSync** on the iPod and tap **Importar**. It requires the NanoSync app on the iPod. See the [NanoSync Mac guide](docs/NANOSYNC-MAC.md).

## Build from source

On macOS:

```sh
brew install pkg-config glib pixman sdl2 python@3.12 ninja
```

On macOS and Linux:

```sh
cd emulator
./build.sh          # downloads QEMU 9.1.2 and builds the nano7 machine
```

Then, on macOS:

```sh
macos/make-app.sh   # creates emulator/dist/NanoEmu.app
```

To run from the command line, see the [macOS guide](docs/MACOS.md#4-without-the-app) and the [emulator notes](emulator/README.md).

## Documentation

| Document | Contents |
|---|---|
| [macOS guide](docs/MACOS.md) | Building, data folder, settings, controls |
| [NanoSync Mac](docs/NANOSYNC-MAC.md) | Sending music to a real iPod |
| [Hardware reference](docs/HARDWARE.md) | Chips, memory map and peripherals |
| [NanoGL](docs/NanoGL.md) | GPU features and test coverage |
| [Research notes](docs/research/README.md) | Reverse engineering notes and main findings |
| [Capture tools](probe/) | Apps that run on the iPod |
| [Changelog](CHANGELOG.md) | Changes in each version |

NanoGL also runs outside the emulator, as the GPU driver in [NanoOS](https://github.com/tenspav/NanoOS).

## Related projects

- [iPod touch 1G in QEMU](https://devos50.github.io/blog/2022/ipod-touch-qemu/) by devos50
- [qemu-ipod-nano](https://github.com/lemonjesus/qemu-ipod-nano), the iPod nano 3G in QEMU
- [iPod classic 6G in QEMU](https://news.ycombinator.com/item?id=49611240)
- [wInd3x](https://github.com/freemyipod/wInd3x) and [S5Late](https://github.com/m-gsch/s5late), nano 7G code execution research
- [freemyipod](https://github.com/freemyipod), the iPod reverse engineering community

## Credits and legal

NanoEmu builds on the work of the wInd3x and NanoApps communities. [QEMU](https://www.qemu.org) is distributed under the GPLv2. The bundled NanoSync app is [GPL-3.0](apps/nanosync-gl/LICENSE), with [third-party notices](apps/nanosync-gl/THIRD_PARTY.md).

This is independent research on hardware owned by the authors, not affiliated with Apple Inc. No Apple firmware is distributed. "iPod" is a trademark of Apple Inc.
