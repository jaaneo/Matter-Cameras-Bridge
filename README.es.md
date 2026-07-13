# 🎥 Matter Cameras Bridge

🇺🇸 [English](README.md) | 🇪🇸 **Español**

[![Fork de](https://img.shields.io/badge/fork%20de-patricktd%2FMatterCameras-blue?logo=github)](https://github.com/patricktd/MatterCameras)
[![Matter](https://img.shields.io/badge/Matter-1.5-6E56CF?logo=matter&logoColor=white)](docs/MATTER-CAMERA.md)
[![NVR](https://img.shields.io/badge/NVR-Frigate-FF6F00?logo=raspberrypi&logoColor=white)](https://frigate.video/)
[![Transcodificación](https://img.shields.io/badge/transcodificaci%C3%B3n-VAAPI%20GPU-EA4335)](#-sobre-este-fork)
[![Node](https://img.shields.io/badge/node-22%2B-3C873A?logo=node.js&logoColor=white)](package.json)
[![Licencia](https://img.shields.io/badge/licencia-ISC-2EA44F)](package.json)
[![Estado](https://img.shields.io/badge/estado-beta-yellow)](#estado-beta)
[![Probado](https://img.shields.io/badge/probado%20en-Xiaomi%2014T%20%7C%20Samsung%20QN90D-1DA1F2?logo=android&logoColor=white)](CHANGELOG.md#-fork-changes--jaaneomatter-cameras-bridge)

> **Beta (pre-1.0)** — la versión se define en `package.json` y solo se incrementa al hacer un release (`npm run release`). Verifícala con `curl http://<host>:3202/api/version`.

![Matter Cameras Bridge dashboard — pairing, camera list, and live previews](docs/images/dashboard.png)

**Bridge compatible con Matter** que expone cámaras RTSP/ONVIF como endpoints **Matter 1.5 Camera** en cualquier hub o controlador con soporte Matter 1.5. Esto **no** es un producto certificado Matter.

> **Aviso de marca registrada:** Matter es una marca registrada de la [Connectivity Standards Alliance](https://csa-iot.org/). Matter Cameras Bridge es un proyecto de código abierto independiente — **no afiliado con la CSA** y **no** es un dispositivo certificado Matter. Funciona con Matter; no es un producto Matter.

**Plataforma principal de pruebas:** [SmartThings](https://www.smartthings.com/) (con soporte Matter 1.5 para cámaras), incluyendo TVs Samsung que actúan como Hub SmartThings incorporado. Otros hubs Matter pueden funcionar a nivel de protocolo a medida que agregan soporte de cámaras — ver [docs/MATTER-CAMERA.md](docs/MATTER-CAMERA.md) para la matriz de funciones y diferencias conocidas entre hubs.

**✅ Verificado funcionando en, en este fork:**
- 📱 **Android** — Xiaomi 14T, live view desde la app SmartThings.
- 📺 **Smart TV Samsung** — QN90D (55"), usando su Hub SmartThings incorporado como controlador Matter.

Ver [CHANGELOG.md](CHANGELOG.md#-fork-changes--jaaneomatter-cameras-bridge) para la lista completa de cambios vs. el proyecto original.

## 🔀 Sobre este fork

Este es un fork de [patricktd/MatterCameras](https://github.com/patricktd/MatterCameras), corriendo en producción contra un NVR casero ([Frigate](https://frigate.video/)) en vez de conectarse directamente a las cámaras. Existe para resolver dos cosas que una instalación básica no maneja de fábrica:

1. **Compartir host con Frigate.** Frigate trae su propio go2rtc embebido y normalmente ocupa los puertos estándar de RTSP/WebRTC restream en el host. Correr el go2rtc de este bridge junto a él necesita puertos distintos y, idealmente, el bridge debería leer los restreams que Frigate ya tiene corriendo en vez de abrir una segunda conexión RTSP por cámara contra las cámaras físicas.
2. **Live view a resolución completa sin corrupción por sobrecarga de CPU.** Transcodificar por software (libx264) una fuente de 4K a H264 para WebRTC en tiempo real puede quedarse atrás en hardware modesto, lo que se ve como un live view corrupto/con bloques del lado del controlador Matter (SmartThings) — no es un bug de codec ni de red, es simplemente un encoder que no da abasto. Este fork agrega codificación acelerada por hardware vía VAAPI.

### Qué es distinto respecto al original

- **Puertos de go2rtc movidos de los valores por defecto de Frigate** — el relay RTSP y WebRTC ahora escuchan en `8654`/`8655` en vez de `8554`/`8555`, para que las dos instancias de go2rtc (la de Frigate y la de este bridge) puedan correr en el mismo host sin chocar. Ver `data/go2rtc.yaml` y la tabla de puertos en `docker-compose.yml`.
- **Las cámaras se alimentan desde el restream de Frigate** (`rtsp://127.0.0.1:8554/<nombre_camara>`) en vez de que un segundo cliente RTSP se conecte directo a cada cámara física. Esto evita superar el límite de clientes RTSP concurrentes que muchas cámaras de consumo imponen, y deja a Frigate como único punto de contacto con la cámara para el video. Las suscripciones a eventos de movimiento ONVIF (usadas para el sensor de ocupación de Matter) siguen hablando directo con la cámara, ya que eso es independiente del camino del video.
- **Transcodificación acelerada por hardware vía VAAPI**, integrada en `docker/go2rtc/Dockerfile` (driver VAAPI Mesa Gallium) y `docker-compose.yml` (paso del dispositivo `/dev/dri`). La plantilla de codificación `h264` por defecto de go2rtc se sobrescribe globalmente en `data/go2rtc.yaml` para codificar en la GPU en vez del CPU, que es lo que hace viable el live view en resolución completa (incluyendo 4K). Esto se validó contra una iGPU AMD (`radeonsi`); las iGPU Intel deberían funcionar igual con el paquete de driver `iHD`/`i965` en vez de `mesa-va-gallium`.

Todo lo demás — la lógica del bridge Matter/matter.js, la Web UI, la detección de movimiento, el descubrimiento ONVIF — es el comportamiento original sin modificar. Ver [docs/INSTALL.md](docs/INSTALL.md) y el resto de la documentación abajo para entender cómo funciona el bridge en sí.

### 📷 Ejemplo de instalación real

`data/cameras.json` está en `.gitignore` (contiene credenciales de cámaras), pero así se ve una instalación real detrás de Frigate — cada cámara abajo fue **agregada apuntando a un nombre de stream de go2rtc de Frigate, no directo a la cámara**:

| 🏷️ Cámara | 📡 Fuente (stream de Frigate) | 🖼️ Resolución | ⚙️ Codificación |
|---|---|---|---|
| 🚪 Recibidor | `EntradaCasa` (principal) | 4K | VAAPI (GPU) |
| 🛋️ Living | `EntradaLiving_hd` (perfil extra/subtype=2 de la cámara) | 1080p | VAAPI (GPU) |
| 🌳 Patio | `Patio` (principal) | 4K | VAAPI (GPU) |
| 🖥️ Oficina | `Oficina_sub` | SD | VAAPI (GPU) |

Elegir el stream correcto de Frigate por cámara importa: no todas las cámaras exponen un "stream extra" de resolución media, y pasar una fuente 4K por codificación *por software* es justo lo que causa el live view corrupto/con bloques mencionado arriba — la codificación por GPU (VAAPI) es lo que hace usable el 4K y el 1080p acá.

## 🏗️ Arquitectura

```
Cámaras → Frigate (NVR + su propio restream go2rtc, puerto 8554/8555)
                      │
                      ▼ rtsp://127.0.0.1:8554/<camara>
        go2rtc (este bridge, puerto 8654/8655, codificación h264 VAAPI)
                      │
                      ▼ WebRTC
   Bridge compatible con Matter (matter.js 0.17) → Hub / controlador Matter (ej. SmartThings)
```

- **Bridge** — endpoints `Camera` (tipo `0x0142`) puenteados con clusters AV Stream + WebRTC
- **go2rtc** — extrae el RTSP restreameado por Frigate, codifica a H264/Opus en la GPU, y maneja el intercambio SDP de WebRTC
- **Web UI** — agregar/quitar cámaras, QR de emparejamiento Matter, sensibilidad de movimiento

## Inicio rápido

**SO del host:** **Linux o macOS** en la misma LAN que tu hub Matter y tus cámaras. (Windows no está soportado como host del bridge — ver [docs/INSTALL.md](docs/INSTALL.md).)

**Requisitos:** Docker + Compose v2, **Node.js 22+** (el script de instalación compila `dist/` en el host antes de levantar Docker), un hub Matter con soporte de **cámaras Matter 1.5**, y al menos una cámara RTSP u ONVIF (o, como acá, un NVR como Frigate ya restreameándolas).

> **La primera ejecución necesita internet** en el host para bajar las imágenes base y construir el stack de Docker (`docker compose up --build`). Después de eso, el bridge corre en tu LAN; las actualizaciones pueden necesitar acceso al registry de nuevo si reconstruyes las imágenes.

> **Seguridad:** la Web UI **no tiene login**. Córrela solo en una **LAN doméstica de confianza**. No expongas el puerto 3202 a internet sin una capa de acceso separada.

```bash
git clone https://github.com/jaaneo/Matter-Cameras-Bridge.git
cd Matter-Cameras-Bridge
bash scripts/setup.sh
```

El script detecta tu IP de LAN, crea `data/config.json` / `data/go2rtc.yaml` / `.env`, corre `npm ci && npm run build`, y levanta **go2rtc** + **app** en Docker.

Si además corres un NVR como Frigate en el mismo host, revisa sus puertos publicados antes de iniciar el bridge y ajusta `data/go2rtc.yaml` / `docker-compose.yml` si chocan (ver [Sobre este fork](#-sobre-este-fork) arriba).

Luego abre `http://<tu-ip-lan>:3202`, empareja el QR de Matter en tu app de hub, y agrega una cámara.

**Guía completa:** [docs/INSTALL.md](docs/INSTALL.md) (emparejamiento, proveedores de cámara, puertos, resolución de problemas, actualizaciones).

Si la detección de IP de LAN falla:

```bash
bash scripts/setup.sh --host 192.168.1.50
```

## Documentación

| Doc | Audiencia |
|-----|----------|
| **[docs/INSTALL.md](docs/INSTALL.md)** | **Empieza acá** — instalación, emparejamiento, cámaras, actualizaciones |
| **[docs/MATTER-CAMERA.md](docs/MATTER-CAMERA.md)** | Matriz de funciones vs. capacidades del hub |
| **[docs/SCALING.md](docs/SCALING.md)** | Límites de hardware y cantidad de cámaras |
| **[docs/WEBRTC-DEBUG.md](docs/WEBRTC-DEBUG.md)** | Depuración de live view / ICE / TURN |
| **[CHANGELOG.md](CHANGELOG.md)** | Historial de versiones |

## Desarrollo

```bash
npm install
npm start          # TypeScript vía tsx (configura matterHost en data/config.json)
npm run build      # compila a dist/
```

Stack Docker local: `./scripts/setup.sh` y luego `docker compose logs -f app`.
Solo la app en el host: `./scripts/setup.sh --dev` y `docker compose up -d go2rtc`.

## Estado (beta)

- [x] Tipo de dispositivo Matter 1.5 Camera (puenteado)
- [x] Live view WebRTC (iOS + Android — verificado en SmartThings)
- [x] Snapshots JPEG y vista previa en tarjeta
- [x] Eventos de movimiento (Zone Management + OccupancySensing + frame-diff RTSP u ONVIF PullPoint)
- [x] ONVIF WS-Discovery (escaneo en Web UI + REST API)
- [x] Transcodificación por hardware (VAAPI) para fuentes en resolución completa (este fork)
- [x] Cámaras alimentadas desde el restream de un NVR en vez de conexión directa (este fork)
- [ ] Auto-descubrimiento periódico ONVIF (rescaneo en segundo plano)
- [ ] Grabación en la nube (Push AV Stream Transport — ver `docs/MATTER-CAMERA.md`)

## Repositorio

Este fork: [github.com/jaaneo/Matter-Cameras-Bridge](https://github.com/jaaneo/Matter-Cameras-Bridge)
Original: [github.com/patricktd/MatterCameras](https://github.com/patricktd/MatterCameras)

## 🤖 Notas de desarrollo

Los cambios de este fork (transcodificación VAAPI, streams desde Frigate, remapeo de puertos, documentación) se hicieron en ~15% con vibecoding usando [Claude Code](https://claude.com/claude-code), en **Ubuntu 26.04 LTS**.
