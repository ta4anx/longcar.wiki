# Installation

## What you need

| Requirement | Notes |
| --- | --- |
| **GNOME 50 on Wayland** | Mutter ScreenCast API ≥ 4, `layout-mode == 1`. Wayland is required; X11 has no virtual outputs. |
| **Fractional scaling** | Enable `scale-monitor-framebuffer` (Settings → *fix enable-fractional-scaling* in the app's Diagnostics does it). Virtual outputs are usually scaled. |
| **Native Sunshine ≥ 2026.914.0** | The Flatpak build is detected and refused: Longcar needs one process per screen. |
| `systemd --user` + `systemd-run` | One transient unit per screen gives Sunshine its own portal identity. |
| **Moonlight** (tablet) / **Artemis** (phone, portrait) | Stock Moonlight locks phones to landscape. |

## Debian package

```bash
sudo apt install ./longcar_0.2.0_amd64.deb
longcarctl setup
```

`longcarctl setup` installs the Shell extension, writes the user service and enables it.
**Log out and back in once on Wayland** — the Quick Settings indicator is only created at
Shell startup.

## From source

```bash
git clone https://github.com/ta4anx/longcar
cd longcar
cargo build --release --workspace
./scripts/install-dev.sh     # binaries into ~/.local, daemon unit, extension
./scripts/run-dev.sh         # daemon + GUI from the tree, cleaned up on exit
```

## Sunshine

Install the native package from the
[Sunshine releases](https://github.com/LizardByte/Sunshine/releases) (`sunshine_*ubuntu*.deb`
for Ubuntu, matching your release):

```bash
sudo apt install ./sunshine_*.deb
longcarctl doctor          # the "sunshine" check must be ok
```

Longcar launches Sunshine itself; do not run a second copy. If Sunshine lives outside
`PATH`, pin it for the daemon:

```bash
systemctl --user edit longcar-daemon
# [Service]
# Environment=SUNSHINE_BIN=/absolute/path/to/sunshine
systemctl --user restart longcar-daemon
```

## First run

1. **`longcarctl doctor`** — fix anything reported (`longcarctl fix <id>`).
2. **Start a screen** — the header ▶ button, the Quick Settings toggle, or
   `longcarctl start`. A virtual monitor appears and GNOME opens its screen picker.
3. **Pick the monitor whose resolution matches the screen** (e.g. `1280×800`). One approval
   per screen; the restore token is reused afterwards. The screen waits in `waitingPortal`
   for up to 120 s.
4. **`longcarctl status`** reaches `ready`; the new connector is visible in Settings →
   Displays and the desktop extends onto it.
5. **Add the host on the tablet** — use the address and port from *Devices → Connection
   info*. Each screen has its own port: slot 0 → `48049`, slot 1 → `48109`, slot 2 →
   `48169`, …
6. **Request a PIN** in Moonlight, then approve it under *Devices* (or
   `longcarctl devices pending <screen>` / `longcarctl devices pair <screen> <id> <pin>`).
7. **Connect**. The screen becomes `streaming`, and *Activity* shows bitrate and fps.

## Uninstall

```bash
sudo apt remove longcar
gnome-extensions uninstall longcar@ta4anx.github.io
rm -rf ~/.config/longcar ~/.local/state/longcar
```
