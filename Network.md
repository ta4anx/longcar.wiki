# Network

Two questions live on the app's **Network** page:

1. **Is my host's own link healthy?** — *Host Wi-Fi link*.
2. **What can this tablet/phone actually get from me?** — *Device speed test*.

<img src="https://raw.githubusercontent.com/ta4anx/longcar/main/docs/screenshots/network.png" alt="Network page">

## Host Wi-Fi link

Read from `iw dev <iface> link` / `iw dev <iface> info` for the interface that carries your
preferred address:

| Row | Meaning |
| --- | --- |
| SSID | Access point the host is associated with. |
| Signal | `dBm`, with a phrase: ≥ −50 excellent, ≥ −60 good, ≥ −70 fair, below that weak. |
| Rates | The rx/tx bitrate the AP negotiated **with this host**. |
| Channel | Channel, width (20/40/80/160 MHz) and frequency. |

This is the laptop's side of the link. It says nothing about the tablet, which usually has
the worse radio — that is what the speed test is for.

## Device speed test

Click **Start test** on the Network page (or `longcarctl network speedtest`). The daemon
opens a short-lived web server on your LAN and shows a URL like:

```
http://192.168.2.11:40299/36ea88dd2103d9d414a01de991aa66cc/
```

Open that address in the tablet's browser. The page:

1. downloads **64 MiB**,
2. uploads **16 MiB**,
3. shows `↓ … Mbps ↑ … Mbps`, and
4. reports both numbers to the daemon so the app shows the result (and a notification).

The listener closes itself once the report arrives, or after **120 s**. `Stop` /
`longcarctl network speedtest --stop` closes it immediately. `--status` prints the current
state and the last result.

### Reading the number

- Compare with your stream: the app shows the sum of the active screens' bitrate caps. A
  1280×800 screen at 10 Mbps needs a steady ~10 Mbps; 100 Mbps measured leaves plenty of
  headroom.
- It is **TCP**. GameStream video is **UDP** and is more sensitive to loss and airtime. If
  the test looks great but the stream stutters, suspect the AP (channel width, neighbours,
  2.4 GHz) rather than raw bandwidth.
- The tablet's Wi-Fi is usually the bottleneck. Test next to the AP once, then where you
  actually sit, and compare.
- The tablet browser itself can be slow: a 2012 tablet may cap out at 60–100 Mbps even on a
  fast link. That still tells you the stream has room.

### Firewall

The listener binds an **ephemeral port** on purpose. If `ufw` (or another default-deny
firewall) is active, the tablet cannot reach it; allow the port printed above for the test:

```bash
sudo ufw allow 40299/tcp      # the port from the URL
sudo ufw delete allow 40299/tcp
```

Closing the test removes the listener, not the firewall rule — delete it afterwards.

### What it does not do

- It never measures the *stream itself*; do that while streaming by watching bitrate/fps in
  Activity.
- No app is installed on the device; it is a plain web page.
- The server serves exactly three routes behind the random token and touches no files.

## CLI

```bash
longcarctl network link                 # host Wi-Fi link
longcarctl network speedtest            # start, prints the URL
longcarctl network speedtest --status   # running? last result?
longcarctl network speedtest --stop
longcarctl network ports                # port table + ufw rules per screen
longcarctl network hosts                # mDNS Sunshine hosts
```

## D-Bus

```
StartSpeedTest() -> s     # speedTest JSON with url/port/expiresAt
StopSpeedTest()
```
The state document carries `speedTest` (running, url, port, expiresAt, downloadMbps,
uploadMbps, measuredAt, client, payloadBytes, error) and `host.wifi`.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Page does not load | Firewall (see above), wrong host address (the page prints the preferred one), or the test expired — start it again. |
| Page loads, download stalls at ~0 | The tablet is on a guest network/VLAN that blocks host-to-client traffic, or the browser throttles background tabs. Keep the tab in front. |
| Great result, bad stream | Airtime/loss (UDP), 2.4 GHz, or a client asking for more than it can decode — see [Troubleshooting](Troubleshooting). |
| Upload much slower than download | Normal on most APs and tablets. |
