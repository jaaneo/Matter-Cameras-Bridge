# 🎥 Matter Cameras Bridge

🇺🇸 **English** | 🇪🇸 [Español](README.es.md)

[![Fork of](https://img.shields.io/badge/fork%20of-patricktd%2FMatterCameras-blue?logo=github)](https://github.com/patricktd/MatterCameras)
[![Matter](https://img.shields.io/badge/Matter-1.5-6E56CF?logo=matter&logoColor=white)](docs/MATTER-CAMERA.md)
[![NVR](https://img.shields.io/badge/NVR-Frigate-FF6F00?logo=raspberrypi&logoColor=white)](https://frigate.video/)
[![Transcode](https://img.shields.io/badge/transcode-VAAPI%20GPU-EA4335)](#about-this-fork)
[![Node](https://img.shields.io/badge/node-22%2B-3C873A?logo=node.js&logoColor=white)](package.json)
[![License](https://img.shields.io/badge/license-ISC-2EA44F)](package.json)
[![Status](https://img.shields.io/badge/status-beta-yellow)](#status-beta)
[![Tested](https://img.shields.io/badge/tested%20on-Xiaomi%2014T%20%7C%20Samsung%20QN90D-1DA1F2?logo=android&logoColor=white)](CHANGELOG.md#-fork-changes--jaaneomatter-cameras-bridge)

> **Beta (pre-1.0)** — version is set in `package.json` and bumped only on release (`npm run release`). Verify with `curl http://<host>:3202/api/version`.

![Matter Cameras Bridge dashboard — pairing, camera list, and live previews](docs/images/dashboard.png)

**Matter-compatible bridge** that exposes RTSP/ONVIF cameras as **Matter 1.5 Camera** endpoints on any Matter 1.5–capable hub or controller. This is **not** a Matter-certified product.

> **Trademark notice:** Matter is a trademark of the [Connectivity Standards Alliance](https://csa-iot.org/). Matter Cameras Bridge is an independent open-source project — **not affiliated with the CSA** and **not** a Matter-certified device. It works with Matter; it is not a Matter product.

**Primary test platform:** [SmartThings](https://www.smartthings.com/) (Matter 1.5 camera support), including Samsung TVs acting as a built-in SmartThings Hub. Other Matter hubs may work at the protocol level as they add camera support — see [docs/MATTER-CAMERA.md](docs/MATTER-CAMERA.md) for the feature matrix and known hub differences.

**✅ Verified working on, in this fork:**
- 📱 **Android** — Xiaomi 14T, SmartThings app live view.
- 📺 **Samsung Smart TV** — QN90D (55"), using its built-in SmartThings Hub as the Matter controller.

See [CHANGELOG.md](CHANGELOG.md#-fork-changes--jaaneomatter-cameras-bridge) for the full list of changes vs. upstream.

## 🔀 About this fork

This is a fork of [patricktd/MatterCameras](https://github.com/patricktd/MatterCameras), running in production against a home NVR ([Frigate](https://frigate.video/)) instead of connecting directly to cameras. It exists to work around two things a bare deployment doesn't handle out of the box:

1. **Sharing a host with Frigate.** Frigate ships its own embedded go2rtc and typically claims the standard RTSP/WebRTC restream ports on the host. Running this bridge's go2rtc alongside it needs different ports and, ideally, the bridge should read Frigate's already-running camera restreams instead of opening a second RTSP connection per camera against the physical cameras.
2. **Full-resolution live view without CPU-bound corruption.** Software (libx264) transcoding a 4K camera source to H264 for WebRTC in real time can fall behind on modest hardware, which shows up as corrupted/blocky live view on the Matter controller (SmartThings) side — not a codec or network bug, just an encoder that can't keep up. This fork adds hardware-accelerated encoding via VAAPI.

### What's different from upstream

- **go2rtc ports moved off the Frigate defaults** — RTSP relay and WebRTC now listen on `8654`/`8655` instead of `8554`/`8555`, so the two go2rtc instances (Frigate's and this bridge's) can run on the same host without a port clash. See `data/go2rtc.yaml` and the port table in `docker-compose.yml`.
- **Cameras are sourced from Frigate's restream** (`rtsp://127.0.0.1:8554/<camera_name>`) rather than connecting a second RTSP client directly to each physical camera. This avoids exceeding the concurrent-RTSP-client limits many consumer cameras impose, and keeps Frigate as the single point of contact with the camera for video. ONVIF motion-event subscriptions (used for the Matter occupancy sensor) still talk to the camera directly, since that's independent of the video path.
- **Hardware-accelerated transcoding via VAAPI**, wired up in `docker/go2rtc/Dockerfile` (Mesa Gallium VAAPI driver) and `docker-compose.yml` (`/dev/dri` passthrough). go2rtc's default `h264` encode template is overridden globally in `data/go2rtc.yaml` to encode on the GPU instead of the CPU, which is what makes full-resolution (including 4K) sources viable for live view. This was validated against an AMD iGPU (`radeonsi`); Intel iGPUs should work the same way with the `iHD`/`i965` driver package instead of `mesa-va-gallium`.

Everything else — the Matter/matter.js bridge logic, the Web UI, motion detection, ONVIF discovery — is unmodified upstream behavior. See [docs/INSTALL.md](docs/INSTALL.md) and the other docs below for how the bridge itself works.

### 📷 Example deployment

`data/cameras.json` is gitignored (it holds camera credentials), but here's what a real deployment behind Frigate looks like — every camera below was **added by pointing at a Frigate go2rtc stream name, not at the camera directly**:

| 🏷️ Camera | 📡 Source (Frigate stream) | 🖼️ Resolution | ⚙️ Encode |
|---|---|---|---|
| 🚪 Recibidor | `EntradaCasa` (main) | 4K | VAAPI (GPU) |
| 🛋️ Living | `EntradaLiving_hd` (camera's extra/subtype=2 profile) | 1080p | VAAPI (GPU) |
| 🌳 Patio | `Patio` (main) | 4K | VAAPI (GPU) |
| 🖥️ Oficina | `Oficina_sub` | SD | VAAPI (GPU) |

Picking the right Frigate stream per camera matters: not every camera exposes a mid-resolution "extra stream," and pushing a 4K source through *software* encoding is what causes the corrupted/blocky live view mentioned above — GPU (VAAPI) encoding is what makes 4K and 1080p usable here.

## 🏗️ Architecture

```
Cameras → Frigate (NVR + its own go2rtc restream, port 8554/8555)
                      │
                      ▼ rtsp://127.0.0.1:8554/<camera>
        go2rtc (this bridge, port 8654/8655, VAAPI h264 encode)
                      │
                      ▼ WebRTC
   Matter-compatible bridge (matter.js 0.17) → Matter hub / controller (e.g. SmartThings)
```

- **Bridge** — bridged `Camera` endpoints (type `0x0142`) with AV Stream + WebRTC clusters
- **go2rtc** — pulls Frigate's restreamed RTSP, encodes to H264/Opus on the GPU, and handles WebRTC SDP exchange
- **Web UI** — add/remove cameras, Matter pairing QR, motion sensitivity

## Quick start

**Host OS:** **Linux or macOS** on the same LAN as your Matter hub and cameras. (Windows is not supported as the bridge host — see [docs/INSTALL.md](docs/INSTALL.md).)

**Requirements:** Docker + Compose v2, **Node.js 22+** (the setup script compiles `dist/` on the host before Docker starts), a Matter hub with **Matter 1.5 camera** support, and at least one RTSP or ONVIF camera (or, as here, an NVR like Frigate already restreaming them).

> **First run needs internet** on the host to pull base images and build the Docker stack (`docker compose up --build`). After that, the bridge runs on your LAN; updates may need registry access again if you rebuild images.

> **Security:** the Web UI has **no login**. Run it only on a **trusted home LAN**. Do not expose port 3202 to the internet without a separate access layer.

```bash
git clone https://github.com/jaaneo/Matter-Cameras-Bridge.git
cd Matter-Cameras-Bridge
bash scripts/setup.sh
```

The script detects your LAN IP, creates `data/config.json` / `data/go2rtc.yaml` / `.env`, runs `npm ci && npm run build`, and starts **go2rtc** + **app** in Docker.

If you also run an NVR like Frigate on the same host, check its published ports before starting the bridge and adjust `data/go2rtc.yaml` / `docker-compose.yml` if they collide (see [About this fork](#about-this-fork) above).

Then open `http://<your-lan-ip>:3202`, pair the Matter QR in your hub app, and add a camera.

**Full walkthrough:** [docs/INSTALL.md](docs/INSTALL.md) (pairing, camera providers, ports, troubleshooting, updates).

If LAN IP detection fails:

```bash
bash scripts/setup.sh --host 192.168.1.50
```

## Documentation

| Doc | Audience |
|-----|----------|
| **[docs/INSTALL.md](docs/INSTALL.md)** | **Start here** — install, pairing, cameras, updates |
| **[docs/MATTER-CAMERA.md](docs/MATTER-CAMERA.md)** | Feature matrix vs hub capabilities |
| **[docs/SCALING.md](docs/SCALING.md)** | Hardware limits and camera count |
| **[docs/WEBRTC-DEBUG.md](docs/WEBRTC-DEBUG.md)** | Debugging live view / ICE / TURN |
| **[CHANGELOG.md](CHANGELOG.md)** | Version history |

## Development

```bash
npm install
npm start          # TypeScript via tsx (set matterHost in data/config.json)
npm run build      # compile to dist/
```

Local Docker stack: `./scripts/setup.sh` then `docker compose logs -f app`.
App-only on host: `./scripts/setup.sh --dev` and `docker compose up -d go2rtc`.

## Status (beta)

- [x] Matter 1.5 Camera device type (bridged)
- [x] Live view WebRTC (iOS + Android — verified on SmartThings)
- [x] JPEG snapshots and card preview
- [x] Motion events (Zone Management + OccupancySensing + RTSP frame-diff or ONVIF PullPoint)
- [x] ONVIF WS-Discovery (Web UI scan + REST API)
- [x] Hardware (VAAPI) transcoding for full-resolution sources (this fork)
- [x] Sourcing cameras from an NVR's restream instead of a direct connection (this fork)
- [ ] ONVIF periodic auto-discovery (background rescan)
- [ ] Cloud recording (Push AV Stream Transport — see `docs/MATTER-CAMERA.md`)

## Repository

This fork: [github.com/jaaneo/Matter-Cameras-Bridge](https://github.com/jaaneo/Matter-Cameras-Bridge)
Upstream: [github.com/patricktd/MatterCameras](https://github.com/patricktd/MatterCameras)

## 🤖 Development notes

This fork's changes (VAAPI transcoding, Frigate-sourced streams, port remap, docs) were built ~15% via vibecoding with [Claude Code](https://claude.com/claude-code), on **Ubuntu 26.04 LTS**.
