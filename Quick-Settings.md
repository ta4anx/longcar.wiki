# Quick Settings

Longcar ships a GNOME 50 Shell extension (`longcar@ta4anx.github.io`). It is a client of the
daemon — it never starts Sunshine or Mutter itself, so what you see is exactly the
daemon's state.

<img src="https://raw.githubusercontent.com/ta4anx/longcar/main/docs/quick-settings.svg" alt="Diagram of the Longcar Quick Settings menu">

*Diagram of the menu — the real one is rendered by GNOME Shell.*

## The toggle

- **Checked** when any screen is `starting`, `waitingPortal`, `ready` or `streaming`.
- **Click** → `StartDefault` (the default preset). **Click again** → `StopAll`.
- Subtitle: `<n> active · <n> live`, or `Daemon unavailable` if the daemon is not on the
  bus (the toggle goes insensitive and recovers by itself when the daemon appears).

## The menu

| Item | Action |
| --- | --- |
| `<n> active · <n> live` | Status header, insensitive. |
| **Screen submenu** (one per screen) | `name — state` (`waitingPortal` shows as *approve in GNOME*). Inside: a mode line (`1280×800 · 10 Mbps · audio · touch · right of primary`), **Start** / **Stop**, **Bitrate** presets, **Position**, **Audio**, **Touch**. |
| **Preset items** | `ApplyPreset(id)` — starts the preset's screens, stops the others. |
| **Add phone screen** | `AddQuickScreen('phone_portrait')` — creates and starts a 1080×2400 Artemis screen. |
| **Restore layout** | Only when a snapshot is pending (`layout-restore-available`). |
| **Open Longcar** | Activates the app window. |

Bitrate presets are 4 / 6 / 8 / 10 / 15 / 20 / 30 Mbps and *No cap*; the current value is
check-marked. Position is `Left / Right / Above / Below` of the screen's current reference
monitor, marked with the current value.

Audio/touch/bitrate changes restart that screen's Sunshine unit → a live stream drops, so
the daemon refuses them with `Conflict` while the screen is `streaming`. Position changes
apply immediately.

## Install and reload

```bash
longcarctl setup                 # package install path
./scripts/build-extension.sh     # source builds the zip into build/
gnome-extensions install --force build/longcar@ta4anx.github.io.shell-extension.zip
gnome-extensions enable longcar@ta4anx.github.io
```

**Log out and back in once on Wayland.** GNOME Shell only creates the indicator at startup,
and `gnome-extensions enable` cannot enable an extension the running Shell has not seen yet
— `longcarctl setup` handles that by adding the UUID to
`org.gnome.shell enabled-extensions` so the next login loads it.

Check it:

```bash
gnome-extensions info longcar@ta4anx.github.io     # State: ACTIVE, Enabled: Yes
journalctl --user -b | grep -i longcar             # no errors expected
```

## Removing it

```bash
gnome-extensions disable longcar@ta4anx.github.io
gnome-extensions uninstall longcar@ta4anx.github.io
```

Disabling the extension has no effect on running screens; the daemon and the app keep
working.
