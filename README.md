# Karakuri Pad

**Turn a Raspberry Pi Pico W (a few dollars) into a wireless adapter for the Switch 2
Pro Controller** — use it on PC / Mac with gyro and rumble, or on the Switch 2 itself with macros and
multi-button GL / GR paddles. The controller stays unmodified, and once the Pico is
flashed no app has to be running.

The same Pico and the same app can also **drive a Switch from your PC**: an on-screen
controller, drag & drop macros, and input recording.

| I want to… | Use | App needed while playing? |
|---|---|---|
| Use my Pro Controller 2 on PC / Mac | [Pro Controller 2 adapter](#pro-controller-2-adapter) | No |
| Add macros and GL / GR combos to my Pro Controller 2 on Switch 2 | [Pro Controller 2 adapter](#pro-controller-2-adapter) | No |
| Control or automate a Switch from my PC | [Switch automation](#switch-automation-from-your-pc) | Yes |

The firmware lives in a separate repository:
[karakuri-firmware](https://github.com/eggletric/karakuri-firmware)

## Pro Controller 2 adapter

The Pico plugs into a USB port and shows up as a gamepad; the Pro Controller 2 connects
to it over Bluetooth. (In the app this is the **Dongle** mode.)

**On PC / Mac**

- The Pro Controller 2 cannot pair wirelessly with a PC or Mac as a gamepad — through
  the Pico it can
- Gyro and rumble work, and C / GL / GR are usable buttons

**On Switch 2 (and Switch)**

- **Standalone macros**: record and loop-play input from the controller alone — 8 slots,
  up to 90 seconds each, with vibration cues instead of a screen
- **GL / GR as button combos**: assign any set of buttons to each paddle and they fire
  together on one press
- HD rumble and gyro are passed through untouched (Pro Controller 2 type)
- Nothing is opened, soldered or modified on the controller

Both features work in every gamepad type, so they are available on PC / Mac as well.

Pick the gamepad type that matches what the Pico is plugged into:

| Plugged into | Gamepad type | Gyro | Rumble |
|---|---|---|---|
| PC / Mac | SInput | Yes | Yes |
| PC / Mac (the safe choice for Steam) | DualShock 4 | Yes | Yes |
| Switch / Switch 2 | Pro Controller | Yes | Strength only |
| Switch / Switch 2 | HORI-compatible pad | No | No |
| Switch 2 only | Pro Controller 2 | Yes | HD rumble |

**Setup**

1. **Install tab**: connect the Pico in BOOTSEL mode and flash the firmware
   (Pico W / Pico 2 W are detected automatically)
2. **Config tab**: choose **Dongle**, pick the gamepad type, and write the settings
3. Plug the Pico into the PC or console and hold the controller's sync button to connect
   (leave the sticks alone while it connects)

From here on the app is only needed to change settings. The in-app "How to use" guide
covers the macro and GL / GR gestures.

## Switch automation from your PC

The Pico plugs into the Switch as a controller, and the app talks to it over Bluetooth
(default, no router needed) or Wi-Fi.

- Drive the console directly from the on-screen controller UI
- Build macros by drag & drop and loop them (for idle farming)
- **Record Pro Controller input** and turn it into a macro (timing is reproduced too) —
  Pro Controller over USB or Pro Controller 2 over Bluetooth
- Passthrough: forward your own controller input straight to the console
- Screen preview from an HDMI capture device

**Setup**

1. **Install tab**: connect the Pico in BOOTSEL mode and flash the firmware
2. **Config tab**: set the mode over USB serial (Bluetooth by default; the device name
   can be changed too. For Wi-Fi, set the SSID / password / static IP)
3. Connect the Pico to the Switch and connect from the bar at the top right (over
   Bluetooth, just pick the device from the scan results)
4. Drive it from the Controller / Macro tabs

## Requirements

| | |
|---|---|
| Raspberry Pi Pico W or Pico 2 W | Required. Plugs into the console or PC over USB |
| Switch 2 Pro Controller | Required for the adapter. Optional for automation (recording and passthrough) |
| Switch Pro Controller (USB) | Optional. Recording and passthrough in automation; not supported by the adapter |
| 2.4GHz Wi-Fi | Optional. Only for Wi-Fi connections in automation (PC and Pico on the same LAN) |
| HDMI capture device | Optional. Used for the screen preview |

The app's UI is available in Japanese and English (toggle at the bottom left; defaults to
the OS language).

## Installation

Grab the build for your platform from the
[latest release](https://github.com/eggletric/karakuri-pad/releases/latest). The app checks
for updates on startup and offers them in the header; the download itself only starts when you
click it.

| | Download |
|---|---|
| macOS (Apple Silicon) | [`karakuri-pad-mac-arm64.dmg`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-mac-arm64.dmg) — signed and notarized |
| macOS (Intel) | [`karakuri-pad-mac-x64.dmg`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-mac-x64.dmg) |
| Windows (x64) | [`karakuri-pad-setup-x64.exe`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-setup-x64.exe) |
| Windows (arm64) | [`karakuri-pad-setup-arm64.exe`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-setup-arm64.exe) |
| Linux (AppImage) | [`x86_64`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-linux-x86_64.AppImage) / [`arm64`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-linux-arm64.AppImage) |
| Linux (deb) | [`amd64`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-linux-amd64.deb) / [`arm64`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-linux-arm64.deb) |
| Linux (rpm) | [`x86_64`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-linux-x86_64.rpm) / [`aarch64`](https://github.com/eggletric/karakuri-pad/releases/latest/download/karakuri-pad-linux-aarch64.rpm) |

These links always resolve to the latest release, because the file names carry no version
number. The Linux arch suffixes differ per package format — that is electron-builder following
each ecosystem's own naming convention.

**Windows builds are unsigned**, so SmartScreen shows a warning on first run. Choose "More
info" and then "Run anyway" if you are happy to. There is no code signing certificate behind
this project.

On **Linux**, talking to the hardware needs a few permissions. The **deb and rpm packages set
everything up automatically on install**: udev rules for the serial port and the HID devices,
and `CAP_NET_RAW` on the binary for Bluetooth (plus the `ld.so.conf.d` entry that capability
requires, since secure-execution mode disables the binary's `$ORIGIN` RUNPATH).

The **AppImage** cannot run install scripts, so there:

- Serial and HID: save the rules below as `/etc/udev/rules.d/70-karakuri-pad.rules`, then run
  `sudo udevadm control --reload-rules && sudo udevadm trigger`. (For serial alone, membership
  in the `dialout` group also works.)
- Bluetooth (the Pico link and Pro Controller 2 recording) needs `CAP_NET_RAW`, which an
  AppImage cannot carry across its FUSE mount — use the deb or rpm package if you need the
  Bluetooth features.

```
# Karakuri Pad - device access for unprivileged users
SUBSYSTEM=="tty", ATTRS{idVendor}=="2e8a", MODE="0666", TAG+="uaccess"
SUBSYSTEM=="tty", ATTRS{idVendor}=="057e", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", ATTRS{idVendor}=="057e", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", ATTRS{idVendor}=="2e8a", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", ATTRS{idVendor}=="054c", ATTRS{idProduct}=="05c4", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", ATTRS{idVendor}=="0f0d", ATTRS{idProduct}=="0092", MODE="0666", TAG+="uaccess"
```

## Development

```bash
yarn install
yarn dev            # Vite + Electron
yarn dist           # build and package for the current platform (no publishing)
yarn dist:mac       # a single platform: dist:mac / dist:win / dist:linux
yarn build:icons    # regenerate build/icon*.png from design/icon.png (macOS only)
```

Releases are built by CI and published from a tag. See [docs/RELEASE.md](docs/RELEASE.md).

If `yarn dev` fails with `Could not locate the bindings file` for node-hid, its compiled
binary was lost to a dependency reinstall — `npm rebuild node-hid` restores it (or
`yarn prebuilds:restore` when downloading is not an option).

## Notes

- This is an **unofficial tool** and is not affiliated with Nintendo
- **Automation in online play risks having your account suspended.** Please keep usage
  to offline, solo play
- Use at your own risk

## License

MIT

## Author

Developed by [Eggletric](https://github.com/eggletric) — the team behind
[DiffyPick](https://diffy-pick.com/), a visual diff & pick tool for database schemas.
