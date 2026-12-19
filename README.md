![Labdash](docs/banner.svg)

# Labdash

Labdash shows the devices, services and network topology of your homelab
in one browser tab. Define your hosts in YAML, then watch CPU, memory,
disk usage and network traffic update live. Open a device to check its
ports, follow a service link or inspect its neighbors on the network map.

![Labdash showing four example devices and simulated metrics](docs/dashboard.jpg)

## Features

**Live data**
- **Real metrics per device** — CPU, RAM, swap, per-filesystem disk usage,
  thermal sensors and per-interface throughput, with sparkline history.
- **Reachability probes** — every service port and web link is probed from
  the backend with a response time, replacing hand-maintained `status:`
  strings that were only as accurate as the last time you edited them.
- **Server-Sent Events** — everything updates without a reload.

**Navigation**
- **Command palette** (`Ctrl+K` or `/`) across devices, services, ports,
  containers and links. Hidden fields are searchable, so a MAC address or a
  container image finds its device.
- **Filters** — type chips and free-text filtering of the device grid.
- **Deep links** — `#/topology`, `#/dashboard/device/atlas`, and so on.
  A reload keeps you where you were.
- **Keyboard** — `1`-`4` switch tabs, arrows move between cards, `s` toggles
  specs, `r` reloads, `?` lists every shortcut.

**Views**
- **Dashboard** — bento grid of device cards with live bars and specs.
- **Topology** — the netmap graph as pan/zoom SVG, tiered by hop distance.
  Discovered hosts are reconciled against `config.yaml` by MAC (then IP), so
  known devices show their configured names and **unknown ones stand out** —
  which is the point: it surfaces devices you didn't know were on the LAN.
- **Servicios** — every service, port, container and link in one sortable
  table with live state.
- **Config** — edit `config.yaml` in the browser with schema validation;
  saving writes a timestamped backup and hot-reloads the dashboard.

**Icons** — 30 preset device icons ship with the dashboard. Click a card's
avatar to pick one for that device, or upload your own; see
[Device icons](#device-icons).

## Architecture

```
browser  ──HTTP/SSE──►  backend (Fastify)  ──SSH──►  your Linux hosts
                              │            ──ubus──►  OpenWrt router
                              │            ──HTTP/TCP probes──►  every service
                              │
                              └──reads──►  /data/netmap/graph.json
                                                 ▲
                                                 │ writes
                              netmap sidecar (host network, NET_RAW)
```

Labdash runs in one container. Fastify serves the frontend and API and
handles the `/router` proxy. The optional [netmap](https://github.com/aurelioochoa/netmap)
container uses the host network and the `NET_RAW` and `NET_ADMIN` capabilities
for discovery. The two containers exchange data through a shared volume.

```
packages/
├── shared/     zod schemas + types shared by both ends
├── backend/    Fastify: API, collectors, probes, netmap watcher
└── frontend/   Vite + TypeScript, no framework
```

## Quick start

Install Git, Make and Docker with Compose. Clone Labdash and copy the
example files before editing them.

```bash
git clone https://github.com/aurelioochoa/labdash.git
cd labdash
cp config/example-config.yaml config/config.yaml
cp config/.env.example config/.env
```

Replace the example devices in `config/config.yaml` with your own. In
`config/.env`, set `SSH_KEY_FILE` to a key for your monitored hosts and
set `ROUTER_URL` only if you use the router proxy.

```bash
make up
```

Open [Labdash on localhost](http://localhost:8080). To add the network
map, follow [Topology](#topology-netmap).

### Local development

Use Node.js 22 or later and pnpm. From the repository root, with the
configuration files in place, run the following commands.

```bash
make install
make dev
```

Open [the Vite dev server](http://localhost:5173). It proxies API calls
to the backend on port 3000. Run `make check` for lint, type checks,
tests and the production build.

## Configuration

### `config/config.yaml`

The device data. Every field is documented in
[`config/example-config.yaml`](config/example-config.yaml) and validated
against a zod schema on load, on save, and in the browser editor.

The top-level keys are `title`, `network` and `devices`. The browser
title defaults to `Labdash`. Set `title` to distinguish multiple installations.
For example, this entry monitors a Linux host over SSH.

```yaml
devices:
  - name: atlas
    ip: 10.20.0.10
    ssh: true              # implies metrics over SSH
    # Explicit form, if you need to override anything:
    metrics:
      type: ssh            # ssh | openwrt | exporter | none
      user: root
      interval: 10         # seconds
```

| `metrics.type` | Use when |
|---|---|
| `ssh` | Any Linux host you can SSH into. Nothing to install. **Default** when `ssh: true`. |
| `openwrt` | OpenWrt 21.02+ router. Uses ubus JSON-RPC. **Default** when `integration: openwrt`. |
| `exporter` | Something already exposing Prometheus text format — set `url:`. |
| `none` | Don't poll this device. |

The legacy `integration: openwrt` shorthand still works.

### Device icons

Thirty preset icons ship with the dashboard, one flat-vector SVG per kind
of thing you're likely to register — network gear, machines, storage,
power, peripherals and clients:

![Preset device icons](docs/icons.png)

Point a device at one by file name:

```yaml
devices:
  - name: atlas
    icon: assets/icons/server-tower.svg
```

Or don't type it at all. **Click a card's avatar** and the gallery opens for
that device: picking an icon rewrites its `icon:` line in `config.yaml` and
saves. The edit is line-level, so comments, blank lines and quoting survive
untouched — see [`setDeviceIcon`](packages/shared/src/config-edit.ts). The
same gallery is docked beside the YAML editor in the **Config** tab, where a
click instead writes at the cursor. Both filter by name or keyword (`nvme`,
`raspberry`, `zigbee`…).

**Upload your own** from either gallery — drop a file on the *Subir* tile or
click it. SVG, PNG, WebP and JPEG up to 512 KB. Uploads land in
`config/icons/` on the server and are served from `/assets/icons/user/`:

```yaml
    icon: assets/icons/user/my-logo.svg
```

That directory is a bind mount, so uploads survive an image rebuild, and
`make deploy` excludes it so a deploy never wipes them. They are deliberately
outside git — they're your data, not the repo's.

Uploaded SVGs are checked for `<script>`, event handlers, `javascript:` URLs
and entity declarations, and rejected if any are present; raster files must
match their declared type in their magic bytes. Whatever gets through is
served with `nosniff` and a `default-src 'none'; sandbox` CSP, so an icon
cannot execute anything even if opened directly.

`icon:` still takes any path under `packages/frontend/public/`, so a vendor
logo committed to the repo works exactly as before, and `avatar:` (an emoji)
is the fallback when a device has no icon at all. The preset catalog lives in
[`packages/shared/src/icons.ts`](packages/shared/src/icons.ts): drop an SVG
into `public/assets/icons/` and add an entry there to extend it.

### `config/.env`

Deploy-time settings — ports, the router password, the SSH key path, and the
netmap scan target. See [`config/.env.example`](config/.env.example); every
variable is commented there.

## Metrics over SSH

The backend keeps one persistent SSH connection per host and runs a single
batched command per poll, reading `/proc/stat`, `/proc/meminfo`,
`/proc/loadavg`, `/proc/uptime`, `df -P -k`, `/proc/net/dev` and
`/sys/class/thermal/*`. One round trip per tick keeps the load negligible
even on very old hardware.

Every section is independently optional: a host with no thermal zones still
reports CPU and RAM. `df -P -k` rather than `-B1` because BusyBox has no
`-B`, and `-P` guarantees one record per line on both BusyBox and coreutils.

**Setup:** point `SSH_KEY_FILE` in `config/.env` at a private key that can
log into every host with `ssh: true`. Prefer a dedicated key:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/labdash -C "labdash" -N ""
for host in 10.20.0.10 10.20.0.20 10.20.0.30; do
  ssh-copy-id -i ~/.ssh/labdash.pub root@"$host"
done
```

For this example, set `SSH_KEY_FILE=~/.ssh/labdash` in `config/.env`.
Compose mounts the key read-only at `/run/secrets/labdash_ssh_key`. To restrict it further,
prefix its line in each host's `authorized_keys` with a
`command="..."` forced command.

## OpenWrt router

CPU and RAM come from ubus JSON-RPC (`rpcd` + `uhttpd-mod-ubus`, shipped by
default on OpenWrt 21.02+; the legacy `luci-mod-rpc` is not needed).

Set `OPENWRT_PASSWORD` in `config/.env`. Earlier versions asked for this in
the browser and kept it in `localStorage` in plaintext — polling now happens
server-side, so it doesn't leave the backend.

`ROUTER_URL` additionally enables a `/router/*` reverse proxy, which lets you
reach LuCI from the dashboard's own origin.

## Topology (netmap)

The Topology tab renders the graph produced by `netmap scan --output`.

netmap is a **separate repo** and is not built by `docker compose`, because a
Rust release build on an ARM SBC takes many minutes. Build it once on a fast
machine with the same architecture as the host. For a local installation,
clone netmap next to Labdash and start the optional profile.

```bash
git clone https://github.com/aurelioochoa/netmap.git ../netmap
make netmap-image
make up-netmap
```

The sidecar runs [`docker/netmap-loop.sh`](docker/netmap-loop.sh), which
scans on an interval (hourly by default — an nmap sweep is noisy) and writes
`graph.json` atomically to a shared volume. **Escanear ahora** in the UI
touches a trigger file that the loop notices within a second.

Tune `NETMAP_TARGET`, `NETMAP_INTERVAL` and `NETMAP_ARGS` in `config/.env`.
`NETMAP_ARGS="--skip nmap"` gives a much faster, quieter sweep.

To use a different checkout, pass `NETMAP_REPO=/path/to/netmap` to
`make netmap-image`. For a remote host, use `make netmap-ship DEPLOY_HOST=...`.
The default `make up` leaves the sidecar off.

## Deploying

```bash
make deploy       DEPLOY_HOST=10.20.0.10 DEPLOY_PORT=8080
make deploy-all   DEPLOY_HOST=10.20.0.10   # also ships the netmap image
```

`deploy` rsyncs the repo (excluding `node_modules`, `dist` and backups) and
rebuilds with `docker compose` on the remote host. To avoid passing
`DEPLOY_HOST` every time, put `DEPLOY_HOST ?= ...` (and any other `DEPLOY_*`
default) in `config/deploy.mk`, which git ignores.

### Upgrading an existing installation

The default deploy directory is `/root/labdash`. To upgrade in place, set
`DEPLOY_PATH` to your existing directory. Back up the remote configuration
and make sure your local `config/config.yaml` and `config/.env` are current.
`make deploy` uses `rsync --delete`, so missing local files can cause their
remote counterparts to be deleted.

The main image is `labdash:latest` and the container names are
`labdash` and `labdash-netmap`. Update scripts that refer to containers by
name. The Compose services remain `dashboard` and `netmap`, and the
`DASHBOARD_PORT` and `DASHBOARD_DNS` variables still work.

If you specified a per-device `key_path` for the key mounted by Compose,
use `/run/secrets/labdash_ssh_key` or remove the override to use the default.
To adopt the new browser title, set `title: Labdash` in `config/config.yaml`.
Existing custom titles are preserved.

## API

| Route | Purpose |
|---|---|
| `GET /api/config` | validated config as JSON |
| `GET /api/config/raw` | raw YAML, for the editor |
| `PUT /api/config` | validate → backup → atomic write → broadcast |
| `POST /api/config/validate` | dry-run validation |
| `GET /api/icons` | preset catalog + uploaded icons |
| `POST /api/icons` | upload one icon (`{name, mime, data}`, data base64) |
| `DELETE /api/icons/:name` | remove an uploaded icon |
| `GET /api/metrics` | latest sample per device |
| `GET /api/metrics/history?device=&window=` | ring-buffer samples |
| `GET /api/health` | latest probe results |
| `POST /api/health/check` | probe everything now |
| `GET /api/topology` | netmap graph + scan timestamp |
| `POST /api/topology/scan` | request a scan |
| `GET /api/stream` | SSE: metrics, health, topology, config |
| `ALL /router/*` | proxy to `ROUTER_URL` |

## Security

Labdash is designed for a **trusted LAN** and has no built-in login.
Require authentication at a reverse proxy before exposing it elsewhere.
The container can access the SSH key and router password, so treat access
to Labdash as equivalent to access to the hosts it monitors.

`PUT /api/config` writes to `config.yaml`, so anyone who can reach the
dashboard can edit it. Mount it read-only if you'd rather it were static.

## Tech stack

Labdash uses TypeScript and a pnpm workspace. The backend uses Fastify,
ssh2, undici, Zod and js-yaml. The frontend uses Vite, vanilla TypeScript,
CodeMirror 6 and locally hosted Inter and JetBrains Mono fonts. The preset
icons were generated with Recraft V4.1 via Higgsfield. Vitest runs parser
tests against fixtures from Armbian, Arch Linux and BusyBox.

## License

Personal project, no license attached yet.
