<div align="center">

<img src="https://raw.githubusercontent.com/ta4anx/longcar/main/docs/logo.svg" width="120" alt="Longcar">

# Longcar wiki

**Virtual displays for Sunshine and Moonlight — turn a tablet or phone into an extra GNOME screen.**

[Repository](https://github.com/ta4anx/longcar) · [Releases](https://github.com/ta4anx/longcar/releases) · [Issues](https://github.com/ta4anx/longcar/issues)

</div>

---

Longcar creates a real virtual monitor on GNOME Wayland with Mutter's ScreenCast API,
places it next to your physical monitors, and streams it with one isolated stock Sunshine
instance per screen to **Moonlight** (tablet) or **Artemis** (phone, portrait).

It extends the **GNOME desktop**, not Android's display topology: the tablet shows a
fullscreen stream of a GNOME monitor.

## Pages

| Page | What is in it |
| --- | --- |
| [Installation](Installation) | package, source build, Sunshine requirements, first run and pairing |
| [Configuration](Configuration) | screens, presets, inputs, bitrate, layout, idle stop, ports, files |
| [Audio](Audio) | per-device audio, host sinks, volume/mute, restoring your speakers |
| [Network](Network) | host Wi-Fi link, end-to-end speed test with the tablet, ports and firewall |
| [Quick-Settings](Quick-Settings) | the GNOME 50 extension: toggle, per-screen submenus, reload steps |
| [Troubleshooting](Troubleshooting) | portal token, codec crashes on old tablets, ports, layout restore, extension |

## At a glance

<img src="https://raw.githubusercontent.com/ta4anx/longcar/main/docs/screenshots/main.png" alt="Screens page">

- **Screens** — virtual output geometry, encoder/codec caps, and the fast controls
  (audio, touch, bitrate preset, position) on every row.
- **Presets** — start a named set of screens at once.
- **Devices** — pending PINs, paired clients, enable/disable, connection info.
- **Network** — host addresses, per-screen port table, copyable `ufw` rules, LAN discovery,
  gateway latency.
- **Audio** — host output, volume/mute, sink per screen, and the "restore host output" escape hatch.
- **Activity** — bitrate sparkline, fps, codec, session history.
- **Settings** — behavior, default preset, and **Diagnostics** (the 14 doctor checks,
  fixes and the display self-test):

<img src="https://raw.githubusercontent.com/ta4anx/longcar/main/docs/screenshots/diagnostics.png" alt="Diagnostics inside Settings">

```mermaid
flowchart LR
  GUI[Longcar app] -->|D-Bus| D[longcar-daemon]
  CLI[longcarctl] -->|D-Bus| D
  EXT[Quick Settings] -->|D-Bus| D
  D -->|ScreenCast + DisplayConfig| M[Mutter]
  D -->|systemd-run unit per screen| S[Sunshine]
  S -->|portal capture| M
  S -->|GameStream| C[Moonlight / Artemis]
```

## Fast paths

```bash
longcarctl status                 # what is running
longcarctl start --screen tablet  # prepare a screen, then approve the picker
longcarctl audio off              # let the device use its own speakers
longcarctl doctor                 # 14 checks, one-click fixes
```

The Quick Settings menu does the same per screen: bitrate presets, position, audio and
touch — see [Quick-Settings](Quick-Settings).
