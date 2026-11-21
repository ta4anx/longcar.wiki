# Audio

Longcar gives every screen its own audio switch and lets you choose which **host sink**
Sunshine captures. This page explains the model and the knobs.

<img src="https://raw.githubusercontent.com/ta4anx/longcar/main/docs/screenshots/audio.png" alt="The Audio page">

## The model

- **Per screen `audio`** → Sunshine's `stream_audio`. On: the client hears the desktop mix.
  Off: the stream carries no audio, so the tablet/phone keeps using its own speakers (music,
  games, a call — whatever runs locally).
- **Per screen `audio_sink`** (optional) → Sunshine's `audio_sink`: capture a specific host
  sink instead of the default one. Useful when the desktop plays to HDMI but you want the
  tablet to hear the laptop speakers, or with a virtual sink of your own.
- **Host output** is shared: the desktop can only play into one sink at a time, so two
  screens with audio on hear the *same* mix. There is no per-device mix.

## Host speakers and Sunshine's virtual sink

On Linux Sunshine creates `sink-sunshine-stereo` / `sink-sunshine-surround51` /
`sink-sunshine-surround71`, switches the default sink to one of them while streaming (so
your speakers go quiet and the capture gets a clean mix) and mutes the physical sink.

If a stream is killed instead of stopped, that switch never gets undone: the desktop keeps
playing into the virtual sink and you hear nothing.

Longcar handles this:

1. Before the first screen starts it snapshots the default sink **plus its volume and mute
   state**.
2. After the last screen stops it restores all three (when *Restore host output* is on,
   `settings.restoreHostAudio`, default true).
3. On daemon startup it heals a stale `sink-sunshine-*` default left by an earlier crash.
4. `longcarctl audio` and the app's Audio page show the current default and flag the stale
   case; **Restore host output** / `longcarctl audio --restore-host` fix it by hand.

Longcar never changes your volume on its own beyond that restore. If a sink is at 0 % or
muted after a restore, move the slider (or `wpctl set-volume <id> 50%`).

## The Audio page

| Section | What it does |
| --- | --- |
| **Host output** | Default sink name + description, volume slider, mute toggle, *Restore host output* (enabled when Sunshine's sink is stale), *Restore automatically when screens stop* (`restoreHostAudio`), Refresh. |
| **Host sinks** | Every sink with its description, `node.name` in monospace, volume %, mute state and a `default` badge. |
| **Screens** | One row per screen: audio switch (`SetScreenAudio`), a capture-sink dropdown (`Host default` + every sink → `SetScreenAudioSink`), and the effective sink. |

Changes restart that screen's Sunshine unit, so a live stream has to be stopped first (the
daemon answers `Conflict` while a screen is `streaming`).

## CLI

```bash
longcarctl audio                      # host default, sinks, per-screen effective sink
longcarctl audio off                  # every device uses its own speakers
longcarctl audio samsung-tab          # legacy: exactly this screen carries audio
longcarctl audio --restore-host       # put the physical sink back
longcarctl screens audio samsung-tab off
longcarctl screens sink samsung-tab auto
longcarctl screens sink samsung-tab alsa_output.pci-0000_04_00.6.HiFi__Speaker__sink
```

## D-Bus

```
SetScreenAudio(s screen_id, b enabled)      SetScreenAudioSink(s screen_id, s sink)
SetSinkVolume(u sink_id, u percent)         SetSinkMuted(u sink_id, b muted)
GetAudioInfo() -> s                         RestoreHostAudio()
UpdateSettings({"restoreHostAudio": bool})
```

`GetAudioInfo` returns the sinks (with volume/mute), the default, each screen's effective
sink, `staleDefault`, and `restoreHostAudio`.

## Virtual sinks of your own

If you want a separate mix (for example "tablet only" audio), create a null sink with
PipeWire and point a screen at it:

```bash
pw-loopback -m '[FL FR]' \
  --capture-props='media.class=Audio/Sink node.name=longcar_tablet node.description="Longcar Tablet"' \
  --playback-props='media.class=Audio/Source' >/dev/null 2>&1 &
```

Then pick `longcar_tablet` as that screen's capture sink. Route apps to it with
`pavucontrol` or `wpctl`. This is outside what Longcar manages; it only uses the sink name.
