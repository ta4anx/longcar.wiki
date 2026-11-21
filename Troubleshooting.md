# Troubleshooting

Start with the app's **Settings → Diagnostics** (or `longcarctl doctor` / `doctor --json`).
It checks the session, GNOME, Mutter, the portal, Sunshine, systemd, GStreamer, fractional
scaling, layout mode, uinput, port families, pending snapshots, the extension and duplicate
resolutions, and offers a fix where one exists.

## A tablet shows a black screen and the decoder crashes

The classic symptom on older tablets (Galaxy Note/Tab, Exynos/Snapdragon era): Moonlight
connect, black screen, then *video decoder crashed*.

**Cause.** The negotiated stream is more than the hardware decoder supports: HEVC or AV1
advertised by the client, a profile/level above the SoC's ability, or — on hosts without a
DRM render node — Sunshine's fallback **Vulkan** H.264 encoder, whose stream some old
decoders reject.

**What to change (in this order):**

1. **H.264 only, from Sunshine's side** — per screen `hevc = off`, `av1 = off`. The SDP no
   longer offers a codec the tablet cannot decode.
2. **Software encoder** — `encoder = software`. It produces baseline/mainstream H.264
   High@4.0, 4:2:0. On the host's log you want:

   ```
   Info: Creating encoder [libx264]
   Info: [libx264] profile High, level 4.0, 4:2:0, 8-bit
   Info: Using negotiated Resolution: 1280x800
   ```

   Use it when `Info: Encoder [vaapi] failed` appears — that means no
   `/dev/dri/renderD*` render node, so Sunshine falls back to Vulkan.
3. **Match the panel** — screen `width × height` = the tablet panel, client resolution the
   same, **30 fps first**, bitrate 8–10 Mbps. Bump to 60 fps only after it works.
4. **Client** — resolution 1280×800 (or the panel), 30 fps, 8–10 Mbps, quality/preset
   setting "optimize game settings" if offered.

If it still crashes, drop to 1280×720@30, then 800×600. A decoder that crashes rather than
erroring is almost always being fed a level/profile or chroma it does not implement.

## Portal approval loops / `portal-timeout`

- The picker lists monitors by resolution: pick the one matching the screen
  (`1280×800`, `2560×1600`, …).
- The screen waits in `waitingPortal` for **120 s**; on timeout it fails with stage
  `PortalAuth` and rolls back.
- A stale token (`[portalgrab] Portal returned no streams … discarding the stale token`)
  re-opens the picker automatically.
- `longcarctl fix reauthorize:<screen>` deletes the token and restarts the screen.
- If the very first connection after approval is black, restart the screen once so Sunshine
  initialises capture with the new token — no second approval needed.

## Two screens with the same resolution

The picker cannot tell them apart, so the config is rejected. Change one screen's mode.

## Port already in use

`ss -ltnup 'sport = :48049'` shows the holder. Common causes: a manually started Sunshine,
a leftover `longcar-sunshine-*` unit, or two screens sharing a slot.

## Layout not restored / `layout-restore-available`

The snapshot is kept when the physical layout changed while screens were active, when the
restore failed, or when `restore_layout_on_stop` is off.

```bash
longcarctl restore-layout     # requires every screen stopped
longcarctl discard-layout
```

## GNOME's "Stop Sharing" indicator killed my screen

Do not press it for Longcar's virtual outputs — it closes the ScreenCast session and
removes the monitor. Longcar notices, stops that screen's Sunshine unit, marks the screen
`error`/`MutterSession` with warning `session-closed`, and keeps the snapshot for a manual
restore. Stop from Longcar or the Quick Settings toggle instead.

## The Quick Settings toggle is missing

The extension only loads at login on Wayland.

```bash
longcarctl setup
gnome-extensions info longcar@ta4anx.github.io   # State: ACTIVE
```

Log out and back in once; see [Quick-Settings](Quick-Settings).

## Daemon unavailable

```bash
systemctl --user status longcar-daemon.service
journalctl --user -u longcar-daemon.service -n 100 --no-pager
systemctl --user restart longcar-daemon.service
```

`longcarctl` exits with code 2 when it cannot reach the daemon; the app shows a status page
with a Retry button.

## Audio plays on the wrong device / no audio

Audio is per screen (`audio` flag). Turn it off on the tablet to use its own speakers, or
on for the tablet and off elsewhere. Only one desktop mix exists — two devices streaming
audio hear the same thing. Changes need the screen to be stopped (or only `ready`).

## Touch does nothing / acts like a mouse

`Touch` (Sunshine's `native_pen_touch`): **on** sends real touch events to a virtual
touchscreen, **off** translates them into pointer input. Games and older applications often
want it off; GNOME with a touch-aware app wants it on.

## The encoder falls back to Vulkan

`Encoder [vaapi] failed` in `sunshine.log` means VAAPI cannot initialise — usually a missing
`/dev/dri/renderD128`. Software encoding works without it; if you want hardware encode,
fix the render node (kernel driver/permissions) and set the screen's encoder back to
`vaapi`.

## Suspend / resume

After resume GNOME may have re-created outputs and the PipeWire node is gone: the screen
goes to `error` and `longcarctl start --screen <id>` prepares a fresh display (the portal
token is usually still valid).

## The stream stutters but the speed test looks fine

The speed test is TCP; the stream is UDP and cares about loss and airtime.

1. Look at **Network → Host Wi-Fi link** — a signal below about −70 dBm or a negotiated rate
   under your bitrate cap means the AP link, not Longcar.
2. Prefer 5 GHz and an 80 MHz channel; check for neighbours with `iw dev <iface> survey`.
3. Run **Device speed test** where you actually sit; tablets often cap at 60–100 Mbps.
4. Lower the screen's bitrate preset (4/6/8 Mbps) and retest before blaming the client.

## Collect diagnostics

```bash
longcarctl doctor --json > /tmp/longcar-doctor.json
longcarctl logs -n 300 > /tmp/longcar-logs.txt
longcarctl status --json > /tmp/longcar-state.json
```

Settings → Diagnostics has *Copy diagnostics*; Activity has *Save diagnostics* (redacted
text file). The offline copy of this page is `docs/TROUBLESHOOTING.md` in the repository.
