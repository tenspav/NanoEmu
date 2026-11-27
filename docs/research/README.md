# Research notes

Reverse engineering notes on the iPod nano 7G (S5L8740/S5L8747). These are working notes: depth and accuracy vary, some start in the middle of a topic, and later notes may correct earlier ones. Addresses refer to the firmware captures used during development.

The curated summary is the [hardware reference](../HARDWARE.md).

## Main findings

- The CPU runs at 342 MHz while its PLL runs at 684 MHz. One clock register write doubles it ([oc.md](oc.md)).
- The GPU runs at 133 MHz and can be raised to 171 MHz within driver limits, or 266 MHz at most ([gpu-clock.md](gpu-clock.md)).
- Homebrew apps share a 40 MB system heap. There is no 8 MB limit per app ([ram-map.md](ram-map.md)).
- The FM radio is part of the Bluetooth chip ([radio.md](radio.md)).
- There is no Wi-Fi hardware ([wifi-verdict.md](wifi-verdict.md)).
- The 240x432, 60 Hz display limits come from the panel itself ([display-cap.md](display-cap.md)).
- The diagnostic boot slot cannot be used without an RSA exploit. A warm chainloader leaves flash untouched ([plan](dualboot-chainloader-plan.md), [analysis](diag-slot-deep-dive.md)).
- The hardware key cannot be read by software ([efuse.md](efuse.md)).

## System and boot

| Note | Topic |
|---|---|
| [bootrom](bootrom.md) | Boot ROM flow and USB recovery mode |
| [llb-analysis](llb-analysis.md) | Second stage bootloader and signature checks |
| [ram-map](ram-map.md) | How the 64 MB of memory are used |
| [cpu-deep-dive](cpu-deep-dive.md) | CPU, caches and clocks |
| [oc](oc.md) | Clock tree and overclocking |
| [sleep](sleep.md) | Sleep and wake |
| [efuse](efuse.md) | Fuses and the hardware key |

## Cold boot and dual boot

| Note | Topic |
|---|---|
| [coldboot-plan](coldboot-plan.md) | Boot chain plan |
| [coldboot-zero-device](coldboot-zero-device.md) | Booting without a device capture |
| [dualboot-research](dualboot-research.md) | Diagnostic mode and dual boot report |
| [dualboot-chainloader-plan](dualboot-chainloader-plan.md) | Chainloader design and plan |
| [chainloader-design](chainloader-design.md) | Hardware shutdown and hand-over notes |
| [diag-boot](diag-boot.md) | Starting another system from the running one |
| [diag-boot-chain](diag-boot-chain.md) | Diagnostic boot path |
| [diag-partition-map](diag-partition-map.md) | Firmware partition table |
| [diag-slot-deep-dive](diag-slot-deep-dive.md) | Feasibility of the diagnostic slot |
| [dumpboot-design](dumpboot-design.md) | Dumping the reserved flash area |

## Display and graphics

| Note | Topic |
|---|---|
| [lcd](lcd.md) | LCD controller |
| [display-cap](display-cap.md) | Resolution and refresh limits |
| [direct-display-path](direct-display-path.md) | Writing straight to the panel |
| [video-out](video-out.md) | Video output |
| [gpu-mbx](gpu-mbx.md) | PowerVR MBX registers |
| [gpu-clock](gpu-clock.md) | GPU and memory clocks |
| [gpu-deep-dive](gpu-deep-dive.md) | GPU performance |
| [mbx-gltest-frame](mbx-gltest-frame.txt) | Captured GPU frame |
| [revc-gles1-plan](revc-gles1-plan.md) | Plan for a GLES 1.1 game port |
| [revc-gles1-port](revc-gles1-port.md) | Port notes |
| [mk64-renderer-tricks](mk64-renderer-tricks.md) | Renderer techniques from a Mario Kart 64 port |

## Video decoding

| Note | Topic |
|---|---|
| [h264-decoder](h264-decoder.md) | Decoder reference |
| [h264-deep](h264-deep.md) | Register layout and parser |
| [h264-real-block](h264-real-block.md) | Telling the H.264 and MPEG-4 blocks apart |
| [h264-fixed-block](h264-fixed-block.md) | Driver behaviour, step by step |
| [h264-emulator-spec](h264-emulator-spec.md) | Emulation plan |
| [device-draft-review](device-draft-review.md) | Review of early GPU and video device code |

## Storage, audio and input

| Note | Topic |
|---|---|
| [nand-fmc](nand-fmc.md) | Flash memory controller |
| [nand-ppn](nand-ppn.md) | Flash protocol |
| [ecc](ecc.md) | Error correction |
| [swap](swap.md) | Using flash for streaming |
| [itunes-sync](itunes-sync.md) | Music library database formats |
| [sync-tool-design](sync-tool-design.md) | Design of a sync tool |
| [audio-path](audio-path.md) | Audio hardware |
| [touch-input](touch-input.md) | Touch screen and buttons |
| [accel](accel.md) | Accelerometer |
| [tilt-controls](tilt-controls.md) | Tilt steering |

## Wireless and accessories

| Note | Topic |
|---|---|
| [bluetooth-stack](bluetooth-stack.md) | Bluetooth chip and software stack |
| [bt-classic-plan](bt-classic-plan.md) | Bluetooth classic host channel |
| [pan](pan.md) | Internet over Bluetooth |
| [radio](radio.md) | FM radio |
| [wifi-verdict](wifi-verdict.md) | Why there is no Wi-Fi |
| [usb-otg-verdict](usb-otg-verdict.md) | USB host and SD cards |
| [dock](dock.md) | Lightning accessories |
| [handheld-8bitdo-cradle](handheld-8bitdo-cradle.md) | Gamepad cradle design |

## App ideas and other topics

| Note | Topic |
|---|---|
| [bench-app-design](bench-app-design.md) | Benchmark app |
| [nanofm-app-design](nanofm-app-design.md) | FM radio app |
| [nanotalk-app-design](nanotalk-app-design.md) | Text to speech app |
| [tiltlab-design](tiltlab-design.md) | Accelerometer demo |
| [usage-hud-design](usage-hud-design.md) | Emulator status panel |
| [voiceover-tts](voiceover-tts.md) | VoiceOver and speech synthesis |
| [linux-rockbox-verdict](linux-rockbox-verdict.md) | Linux and Rockbox feasibility |
| [treasure-hunt](treasure-hunt.md) | Unused hardware and software features |

## Supporting files

[mbx-ctex-ref.py](mbx-ctex-ref.py), [mbx-vgp-interp.py](mbx-vgp-interp.py) and [mbx-vgp-templates.txt](mbx-vgp-templates.txt) are references for the GPU work.
