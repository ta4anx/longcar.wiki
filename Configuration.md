# Configuration

Everything lives in `~/.config/longcar/config.toml` (mode `0600`); the app and
`longcarctl` write it, so edit it only while the daemon is stopped.

## Screens

| Field | Meaning |
| --- | --- |
| `width`, `height`, `refresh_hz` | Virtual output mode. Must be unique across screens (GNOME's picker identifies monitors by resolution). |
| `scale` | Requested fractional scale; clamped to the closest scale Mutter reports for that mode. |
| `position`, `relative_to`, `alignment` | Placement: `left/right/above/below` of `primary` or another screen, aligned `start/center/end`. |
| `slot` | Port family 0–7 (`48049 + 60 × slot`). Change only while the screen is off. |
| `encoder` | `auto`, `vaapi`, `nvenc`, `vulkan`, `software`. |
| `hevc`, `av1` | `auto/off/main/main10`; `off` makes Sunshine advertise H.264 only. |
| `max_bitrate_kbps` | 0 = no cap, otherwise 1000–200000. The client may ask for less. |
| `max_resolution` | Optional `WxH` downscale cap. |
| `cursor` | `hidden`, `embedded`, `metadata`. |
| `audio` | Stream this screen's audio to its client (`stream_audio`). Off = the device keeps its own speakers. See [Audio](Audio). |
| `audio_sink` | Host sink to capture (`audio_sink`); empty = the host default. |
| `keyboard`, `mouse`, `controller` | Allow each input device from this screen's client (Sunshine keys of the same name). |
| `touch` | Send native pen/touch events (`native_pen_touch`). Off = touches are translated to pointer input instead of a virtual touchscreen. |

## Presets

A preset is a named list of screens. Starting it starts the screens it lists and stops
the screens it does not; screens already running are left alone. `general.default_preset`
is what the ▶ button and the Quick Settings toggle start.

## Audio

Audio has its own page — see [Audio](Audio) — and its own wiki page for host sinks,
volume/mute and restoring your speakers. The short version: each screen has an `audio`
flag, an optional `audio_sink`, and the daemon snapshots and restores the host's default
sink, volume and mute state around streaming.

Audio is **per device** now: each screen has its own `audio` flag. Useful cases:

- One tablet with sound, the desktop speakers quiet → enable audio on that screen only.
- The tablet should play its own audio (music, games) → disable audio on that screen; the
  stream carries no audio and the tablet uses its own output.
- Two tablets → both can stream audio, but they will hear the same desktop mix.

Changes restart that screen's Sunshine unit, which ends a live stream; stop the screen
first (`longcarctl stop --screen <id>`), or flip the switch while it is only `ready`.
The legacy `SetAudioScreen` D-Bus method and `longcarctl audio <screen|off>` set the
exclusive "exactly one device gets audio" view.

## Touch

`touch = true` creates a virtual touchscreen: taps, drags and pinch land as real touch
events. `touch = false` translates them into pointer input, which is what older
applications and games that ignore touch expect. Switch it per screen in the app row or
with `SetScreenTouch`.

Sunshine shares GNOME's single input seat: every stream drives the same pointer and
keyboard, and paired clients have full control of your desktop.

## Bitrate and layout quick controls

- **Bitrate presets** (4/6/8/10/15/20/30 Mbps, or no cap) apply `max_bitrate_kbps` and
  restart that screen's unit.
- **Position** applies `position`/`relative_to`/`alignment` and re-plans the layout live,
  without restarting anything (no new portal approval).

Both are in each screen row, in the Quick Settings menu, and over D-Bus
(`SetScreenBitrate`, `SetScreenLayout`).

## Behavior settings

| Setting | Effect |
| --- | --- |
| `autostart_screens` | Start the default preset 3 s after the daemon starts at login. |
| `notifications` | Portal-approval prompts, connects, Sunshine failures, layout-restore hints. |
| `stop_when_idle_minutes` | Stop every screen after that many minutes without a connected client; `0` disables. |
| `restore_layout_on_stop` | Put the physical monitors back when the last screen stops. |
| `onboarding_complete` | Hides the first-run dialog. |

## Ports

`base = 48049 + 60 × slot`:

| Slot | Moonlight HTTP | Web UI | Control HTTPS | RTSP | Video UDP | Control UDP | Audio UDP |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 48049 | 48050 | 48044 | 48070 | 48058 | 48059 | 48060 |
| 1 | 48109 | 48110 | 48104 | 48130 | 48118 | 48119 | 48120 |
| 2 | 48169 | 48170 | 48164 | 48190 | 48178 | 48179 | 48180 |
| 3 | 48229 | 48230 | 48224 | 48250 | 48238 | 48239 | 48240 |

`longcarctl network ports` prints the table plus copyable `ufw` rules for one screen.

## Files

| Path | Mode | Content |
| --- | --- | --- |
| `~/.config/longcar/config.toml` | 0600 | screens, presets, behavior |
| `~/.config/longcar/instances/<id>/credentials.json` | 0600 | Sunshine API credentials |
| `~/.config/longcar/instances/<id>/sunshine/sunshine.conf` | 0600 | generated per screen |
| `~/.config/longcar/instances/<id>/sunshine/sunshine_state.json` | 0600 | pairings, Sunshine state |
| `~/.config/longcar/instances/<id>/sunshine/portal_token*` | 0600 | portal restore token |
| `~/.local/state/longcar/layout-snapshot.json` | 0600 | pre-start layout |
| `~/.local/state/longcar/sessions.jsonl` | 0600 | session history (rotated at 1 MiB) |

## Export and import

```bash
longcarctl export -o longcar-config.toml     # or omit -o for stdout
longcarctl import longcar-config.toml --yes  # replaces screens, presets and settings
```

Import refuses while any screen is active or being prepared, and validates the file before
writing it (invalid files leave the current configuration untouched).

## D-Bus

Bus `io.github.ta4anx.Longcar.Daemon`, path `/io/github/ta4anx/Longcar/Daemon`,
interface `io.github.ta4anx.Longcar.Daemon.Control`, signal `StateChanged(s json)`.
Quick-control methods: `SetScreenAudio(s,b)`, `SetScreenTouch(s,b)`,
`SetScreenBitrate(s,u)`, `SetScreenLayout(s,s,s,s)`. Everything the app does is available
there; there is no network listener.

```bash
gdbus call --session --dest io.github.ta4anx.Longcar.Daemon \
  --object-path /io/github/ta4anx/Longcar/Daemon \
  --method io.github.ta4anx.Longcar.Daemon.Control.SetScreenBitrate samsung-tab 8000
```
