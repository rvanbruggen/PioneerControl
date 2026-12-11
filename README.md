# PioneerControl

A web-based remote control for Pioneer network-connected amplifiers/receivers. Built as a replacement for the discontinued Pioneer Android app.

**Current version: 0.13.0**

## Why this project?

Pioneer's official Android app for controlling their network-connected amplifiers is no longer supported on modern Android versions. The APK can no longer be installed on recent phones. This project reverse-engineers the amplifier's built-in web control protocol and provides a modern, responsive web interface that works on any device with a browser.

## Features

- **Multi-zone control** — Main Zone, Zone 2, and HD Zone
- **Power on/off** per zone
- **Volume control** — stepped slider per zone (20 ticks, 4.6 dB each, from -80 to +12 dB) with live dB readout, plus mute button per zone
- **Configurable input sources** — `sources.md` in the project sets the default inputs per zone for all users; individuals can still override via Settings
- **Live status display** — real-time power state, volume level (in dB), active input, and listening mode
- **Configurable app name** — rename the app to anything you like
- **Zero setup per device** — the amplifier's IP is configured once on the server (Docker container or `proxy.py`); the settings screen explains where each setting lives
- **CORS proxy** — `proxy.py` sidesteps browser CORS restrictions for local use
- **Docker deployment** — nginx container serving the app over HTTPS and proxying to the amp
- **Resilient connection** — request timeouts and automatic reconnect after the proxy restarts or the phone wakes up
- **Responsive design** — optimized for phones, tablets, and desktops
- **Dark theme** — easy on the eyes for home theater use
- **Installable PWA** — install as a home-screen app on any phone or desktop via the browser's "Install app" / "Add to Home Screen" prompt; works offline once cached
- **No build step** — vanilla HTML/CSS/JS, served by the container or `proxy.py`

## How it works

The app is always served by a small server on your local network (the Docker container or `proxy.py`), which forwards its requests to the Pioneer amplifier. The amplifier's IP address is configured on that server only: `AMP_IP` in `docker-compose.yml`, or the first argument to `proxy.py`. The browser never needs to know it. Requests use the same HTTP protocol as the original built-in web interface:

- **Commands** are sent via `POST http://<amp-ip>/EventHandler.asp` with the body `WebToHostItem=<command>`
- **Status** is polled via `GET http://<amp-ip>/StatusHandler.asp` which returns JSON with the full amplifier state

The protocol was reverse-engineered from the amplifier's built-in Interactive Operating Guide (included in the `PioneerSources/` directory for reference).

## Supported models

The protocol should work with Pioneer SC and VSX series receivers from approximately 2014-2016, including but not limited to:

- SC-89, SC-87, SC-85, SC-82, SC-81
- SC-LX88, SC-LX78, SC-LX58
- SC-2024, SC-1524, SC-1529, SC-1229, SC-1224
- VSX-80, VSX-1124, VSX-1129, VSX-924
- VSA-1124

## Getting started

### Option 1: Run on a NAS or home server (best for sharing)

Run the proxy on an always-on device (Synology NAS, Raspberry Pi, etc.) and
every phone, tablet, or computer on your network can open the app with no
installation at all — just a URL.

**Synology NAS setup:**
1. Install Python 3 from the Synology Package Center
2. Copy this repository to the NAS (e.g. via File Station to `/volume1/pioneer`)
3. In DSM → Control Panel → Task Scheduler → Create → Triggered Task → User-defined script:
   - Trigger: Boot-up
   - Command: `python3 /volume1/pioneer/proxy.py 192.168.68.60 8080 0.0.0.0`
4. Run the task once manually to start it
5. Share `http://<nas-ip>:8080/` with family — works on any phone or browser, no setup needed

### Option 2: Run locally on your own computer

1. Clone or download this repository
2. Run `python3 proxy.py <amp-ip>` (e.g. `python3 proxy.py 192.168.68.60`)
3. Open `http://localhost:8080/` in your browser

The app auto-connects when opened via HTTP — no settings screen needed.

### Option 3: Run in Docker (recommended for a home server)

An nginx container serves the app over HTTPS and forwards `EventHandler.asp` /
`StatusHandler.asp` to the amplifier — the same job `proxy.py` does, with the
same headers the amp expects.

**Requirements:** a machine on the same network as the amplifier with Docker
and the Docker Compose plugin (`docker compose version`) and git.

| Setting (`docker-compose.yml`) | Example value | Meaning |
|---|---|---|
| `AMP_IP` | `192.168.68.60` | Your amplifier's IP |
| `HOST_IP` | `192.168.68.78` | The Docker host's IP — written into the self-signed certificate |
| `HTTPS_PORT` | `8443` | Must match the HTTPS host port mapping |
| ports | `8443:443`, `8081:80` | HTTPS app; plain HTTP redirects to HTTPS. Change the left-hand numbers if those ports are taken |

- A self-signed certificate is generated on first start and kept in the `certs`
  volume, so users only accept the browser warning once (not after every rebuild).
  HTTPS is what lets Chrome on Android offer "Install app".
- `sources.md` is mounted from the host: edit it there and reload the page — no rebuild.
- `docker ps` shows the container as `healthy` once nginx is up (`/healthz` on port 80).

**First-time setup** — on the Docker host (the repository is public, so no
GitHub login or SSH key is needed):

```bash
git clone https://github.com/rvanbruggen/PioneerControl.git ~/PioneerControl
cd ~/PioneerControl
nano docker-compose.yml          # set AMP_IP and HOST_IP; adjust ports if needed
docker compose up -d --build
docker ps --filter name=pioneer-control   # wait for "(healthy)"
```

Then open `https://<HOST_IP>:8443/`, click **Advanced → Proceed** once, and
the app auto-connects.

Keep your `docker-compose.yml` edits when updating: `git pull` merges them as
long as the same lines didn't change upstream (otherwise run `git stash`,
`git pull`, `git stash pop`).

**Updating** to the latest version:

```bash
cd ~/PioneerControl && git pull && docker compose up -d --build
```

**Useful commands** (on the Docker host, in `~/PioneerControl`):

```bash
docker compose logs -f           # nginx access/error log
docker compose up -d             # apply changed docker-compose.yml values
docker compose down              # stop and remove the container (certificate volume is kept)
docker compose down -v           # also delete the certificate, e.g. after changing HOST_IP
```

## Deploying updates to the NAS

> If you have moved to Docker (Option 3), don't run `deploy.sh` any more — it
> restarts `proxy.py` on the NAS. See Option 3 for updating the container.

Once the NAS is set up, use the `deploy.sh` script to push updates without manual SSH steps:

```bash
./deploy.sh
```

This will:
1. Copy all app files to the NAS via tar-over-SSH (skipping `sources.md` so NAS edits are preserved)
2. Generate a self-signed TLS certificate on the NAS if one doesn't already exist (required for PWA install on Android Chrome)
3. Stop the old proxy and start the new one, serving over HTTPS

**First-time SSH setup** (do this once so you're never prompted for a password):
```bash
ssh-copy-id rikvanbruggen@192.168.68.79
```

**First-time `sources.md` deploy** (the sync script intentionally skips this file on subsequent runs so NAS edits are preserved):
```bash
scp sources.md rikvanbruggen@192.168.68.79:/volume1/homes/rikvanbruggen/RixPioneerControl/
```

## Network requirements

- Your device (phone/tablet/laptop) must be on the **same local network** as the amplifier
- The amplifier must have a network connection (wired or wireless) and a known IP address
- No internet connection is required — all communication is local

## Protocol reference

### Command codes

| Command | Description |
|---------|-------------|
| `PO` / `PF` | Main zone power on / off |
| `APO` / `APF` | Zone 2 power on / off |
| `ZEA` / `ZEF` | HD Zone power on / off |
| `VU` / `VD` | Main zone volume up / down |
| `ZU` / `ZD` | Zone 2 volume up / down |
| `HZU` / `HZD` | HD Zone volume up / down |
| `###VL` | Set main zone volume directly (3-digit code, dB = (code−161)/2) |
| `MZ` | Main zone mute toggle |
| `Z2MZ` | Zone 2 mute toggle |
| `HZMUT` | HD Zone mute toggle |
| `##FN` | Select input (e.g. `25FN` = BD, `04FN` = DVD) |
| `##ZS` | Zone 2 input select (e.g. `04ZS` = DVD, `06ZS` = SAT/CBL) |
| `##ZEA` | HD Zone input select (e.g. `04ZEA` = DVD) |
| `?AST` | Query audio status |
| `?RGC` | Query general status |

### Input function codes

| Code | Input |
|------|-------|
| 00 | Phono |
| 01 | CD |
| 02 | Tuner |
| 04 | DVD |
| 05 | TV |
| 06 | SAT/CBL |
| 17 | iPod/USB |
| 19-24 | HDMI 1-6 |
| 25 | BD |
| 26 | Network |
| 33 | BT Audio |
| 34 | HDMI 7 |
| 38 | Internet Radio |
| 44 | Media Server |
| 57 | Spotify |

### Status response

The `StatusHandler.asp` endpoint returns JSON:

```json
{
  "MN": "SC-LX88/SYXJ8",
  "LC": "lastCommand",
  "A": 5,
  "L": "0110",
  "Z": [
    { "MZ": { "P": 1, "V": 117, "M": 0, "F": 25 } },
    { "Z2": { "P": 0, "V": 0, "M": 0, "F": 6 } },
    { "HZ": { "P": 0, "V": -1, "M": 0, "F": 25 } }
  ]
}
```

- `P`: Power (1=on, 0=off)
- `V`: Volume (raw value; dB = (V - 161) / 2)
- `M`: Mute (1=muted, 0=unmuted)
- `F`: Input function code

## Configuring default input sources

The file `sources.md` in the project root controls which input sources appear
by default for each zone. Edit it in any text editor — it is plain text with
simple `## Zone Name` headings and a comma-separated list of input names.

When a user opens the app for the first time (no personal settings saved yet),
the app fetches `sources.md` automatically and shows only the listed inputs.
This means family members on the NAS never need to touch the Settings screen —
they just get the right inputs straight away.

Individual users can still go to Settings (gear icon) and check/uncheck inputs
for their own device. Their choice is saved locally and takes priority over
`sources.md`. To reset back to the file defaults they can clear the site data
for the page.

**Updating defaults for everyone:** edit `sources.md` on the NAS, save, done.
Devices that already have personal settings saved are not affected (those take
priority). Fresh devices or devices after a settings reset will pick up the
new defaults on next load.

## Project structure

```
PioneerControl/
├── index.html             # Main page
├── app.js                 # Application logic & network layer
├── style.css              # Responsive styles
├── manifest.json          # PWA manifest (name, icon, display mode)
├── icon.svg               # App icon used by PWA and browser tab
├── sw.js                  # Service worker (app-shell caching, offline support)
├── proxy.py               # Local CORS proxy (run to bypass browser restrictions)
├── deploy.sh              # One-command deploy: rsync to NAS + restart proxy
├── sources.md             # Default input sources per zone (edit to customise for all users)
├── Dockerfile             # nginx image serving the app + amp reverse proxy (draft)
├── docker-compose.yml     # Compose service (set AMP_IP here)
├── docker/                # nginx config template and entrypoint
├── PioneerSources/        # Original Pioneer web interface (reference, do not modify)
├── CLAUDE.md              # AI coding assistant instructions
├── LICENSE                # MIT License
└── README.md              # This file
```

## Version history

- **0.13.0** — Removed the amplifier IP and proxy address fields from Settings. The app now always connects through the server it was loaded from (Docker container or `proxy.py`), which holds the amp IP; old saved addresses are cleared. Settings shows which server is used and has a "How the connection works" section explaining where to configure the amp IP (`docker-compose.yml` / `proxy.py` argument), default sources (`sources.md`) and what is stored per device. Opening `index.html` directly from disk is no longer supported; the app shows a message pointing to the container or `proxy.py` instead.
- **0.12.1** — Fix: the app no longer stays disconnected when opened over HTTPS from the Docker container with an old amp IP still saved in the browser. On an https page, requests now always go through the server that served the page, since plain http requests to the amp are blocked as mixed content. Service worker cache bumped.
- **0.12.0** — Finer volume sliders: 20 ticks instead of 10 over the same -80 to +12 dB range, so each tick is 4.6 dB instead of 9.2 dB. Tick labels on even levels with dots in between, centred exactly under the slider positions. Zone 2 / HD Zone slider targets now use the same dB mapping as the labels. Service worker cache bumped so installed apps pick up the new version (0.11.1 had not bumped it).
- **0.11.1** — Fix Zone 2 / HD Zone volume slider snapping back to 0 without changing the volume. The amp sometimes reports volume `0` ("---") for a zone that is on and playing; the app now keeps showing the last real volume instead. If the volume is unknown when the slider is moved, the app nudges a few steps and finishes the move once the amp reports its real volume (previously it silently sent nothing). Volume steps are now sent one after another instead of firing 50 ms timers in parallel, so steps are no longer dropped.
- **0.11.0** — Docker deployment and connection reliability. New nginx-based Docker setup (HTTPS with a persistent self-signed certificate, HTTP→HTTPS redirect, health check, host-mounted `sources.md`) replaces the NAS proxy. Connectivity fixes: requests now time out after 5 s instead of hanging when the proxy/amp is unreachable, polls no longer stack up, restarting polling can't leave an orphaned interval, the status dot only turns green for a valid status response, polling pauses while the page is hidden and restarts when it's visible again (phone wake), and the unload cleanup commands (`KOF`, `CLRLC`) are actually delivered.
- **0.10.0** — Stepped volume sliders: replace smooth 0–100% sliders with fixed 0–10 level controls with visible tick marks. Each level maps to a specific dB value (~9.2 dB per step), making volume changes predictable and preventing accidental jumps on touchscreens.
- **0.9.9** — Add PNG icons (192×192 and 512×512) required by Chrome on Android to show the PWA install prompt. SVG-only manifests are not sufficient for the install banner.
- **0.9.8** — Strip any `http://`/`https://` protocol prefix from proxy/amp addresses on save and on startup, so pasting a full URL into the Settings field works correctly.
- **0.9.7** — Fix app not connecting when served over HTTPS. Auto-detection of proxy address now works for both HTTP and HTTPS. Request URLs now use relative paths when the proxy is the page origin, avoiding mixed-content blocking.
- **0.9.6** — HTTPS support in `proxy.py`: auto-detects `cert.pem`/`key.pem` in the app directory and serves over HTTPS when present. `deploy.sh` now auto-generates a self-signed certificate on the NAS on first deploy. Required for Chrome on Android to show the PWA install prompt.
- **0.9.5** — `deploy.sh`: one-command deploy script — copies app files to the NAS via tar-over-SSH and restarts the proxy. Excludes `sources.md` (NAS copy preserved). SSH key auth recommended.
- **0.9.4** — Progressive Web App (PWA) support: `manifest.json`, `icon.svg`, and `sw.js` service worker added. Install the app from any browser via "Install app" / "Add to Home Screen". App shell is cached for fast load and basic offline resilience. Amp communication is always network-only.
- **0.9.3** — Fix Zone 2 and HD Zone slider not changing volume. Root cause: the Pioneer HTTP interface has no direct volume-set command for these zones (`###ZV` / `###HZV` are not supported — only `ZU`/`ZD`/`HZU`/`HZD` step commands exist). Now tracks the current volume code from the status poll and sends the correct number of up/down steps at 50 ms intervals when the slider is released.
- **0.9.2** — Fix slider event handling: use `change` event (reliable on release) instead of `mouseup` (misses if pointer drifts off thumb). Block poll-driven snap-back during active dragging.
- **0.9.1** — Replace +/− volume buttons and clickable dB display with a per-zone slider (0–100%) and mute button. Slider updates live dB readout while dragging; releases the command on mouse/touch up.
- **0.9.0** — Milestone release. All three zones fully working: power, volume, mute, and input selection for Main Zone, Zone 2, and HD Zone. Responsive dark-theme UI, collapsible zones, direct dB volume entry, `sources.md` for shared defaults, CORS proxy for NAS/server hosting.
- **0.2.4** — Fix Zone 2 and HD Zone input selection. Correct command format: Zone 2 uses `##ZS` (e.g. `04ZS`), HD Zone uses `##ZEA` (e.g. `04ZEA`) — not the `Z2F##`/`ZEA##` formats previously used. Also corrected HTTP `Content-Type` to `text/plain;charset=UTF-8` to match Pioneer's own web interface. Removed unused TCP/port-23 code from `proxy.py`.
- **0.2.3** — Commands now sent via TCP port 23 (Pioneer IP Control) instead of HTTP POST. Fixes Zone 2 (and HD Zone) input selection, which the amp's HTTP interface silently ignores. Status polling remains on HTTP. Falls back to HTTP if TCP is unavailable.
- **0.2.2** — Clickable zone titles (h2) toggle expand/collapse. Main Zone and Zone 2 now expand by default on load.
- **0.2.1** — `sources.md` configuration file: edit once on the NAS to set default input sources for all users. No per-device setup needed for family members.
- **0.2.0** — CORS proxy (`proxy.py`) for browsers that block direct HTTP requests. Configurable app name. Separate amp IP / proxy address fields in settings. Per-zone configurable input sources (checkboxes in settings). Direct volume entry by clicking the dB display. Disconnect button.
- **0.1.0** — Initial release. Multi-zone control (power, volume, mute, input select), live status polling, responsive dark-theme UI.

## License

MIT License. See [LICENSE](LICENSE) for details.

Created by Rik Van Bruggen as open source software using different AI coding tools. Use at your own risk.
