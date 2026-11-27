# The emulator

QEMU 9.1.2 with an added machine, `nano7`: the iPod nano 7G (2012), an S5L8747-class chip with one ARM core. QEMU has no Cortex-A5, so Cortex-A7 stands in for it.

## Layout

| Path | Contents |
|---|---|
| `machine/` | The `nano7` device sources and the patches applied to QEMU |
| `build.sh` | Downloads QEMU, installs the machine and builds it |
| `run.sh` | Command line launcher; the header comment lists every option |
| `macos/` | Builds `NanoEmu.app` |
| `fixups/` | Files and scripts used to resume a memory capture |
| `tools/` | Test and inspection scripts |
| `screens/` | Screenshots from test runs |
| `boot-progress.md` | Development journal, with detailed reverse engineering notes |

## Build

```sh
./build.sh
```

## Run a capture

With the capture in `../dumps/snap6/`:

```sh
./run.sh --ramfull ../dumps/snap6/ram-full.bin --iram ../dumps/snap6/iram.bin \
  --ctx fixups/snap6-ctx.bin --overlay ../dumps/snap6/overlay.bin \
  --os-poke-file fixups/snap6-resume.poke --torn-map ../dumps/snap6/torn-map.bin \
  --nand-miss oracle --vnc 5 \
  -M nano7,mmu=0x08b28000,torn-ignore-pc=0x093d2a80:0x093d4100
```

Connect a VNC viewer to port 5905. The mouse is the touch screen; `H`, `P` and `Space` are the Home, Power and Play/Pause buttons.

## Memory map

| Region | Address | Size |
|---|---|---|
| DRAM | `0x08000000` | 64 MB |
| Boot ROM | `0x20000000` | 256 KB window |
| SRAM | `0x22000000` | 256 KB |

Accesses to peripherals that are not implemented are logged once to standard error.
