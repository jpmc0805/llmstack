# 🦙 LLMStack — Local AI Inference Stack

A **GPU-accelerated**, **privacy-first** local LLM stack built with Docker.
Run large language models entirely on your own hardware: after a one-time
online provisioning phase, the stack runs on an internal Docker network
with **no route to the LAN or the internet**.

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA-GPU%20Accelerated-76B900?logo=nvidia&logoColor=white)
![SELinux](https://img.shields.io/badge/SELinux-Enforcing-CC0000?logo=redhat&logoColor=white)
![Offline](https://img.shields.io/badge/Network-Air--gapped-555555)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Network Design](#network-design)
- [Security Hardening](#security-hardening)
- [Threat Model and Non-Goals](#threat-model-and-non-goals)
- [Updating and Backups](#updating-and-backups)
- [Troubleshooting](#troubleshooting)
- [SELinux on Fedora](#selinux-on-fedora)
- [Project Structure](#project-structure)

---

## Overview

LLMStack runs two services in a private Docker network:

| Service | Image (pinned) | Purpose |
|---|---|---|
| **Ollama** | `ollama/ollama:0.40.22` | LLM inference engine — serves models via HTTP API |
| **Open WebUI** | `ghcr.io/open-webui/open-webui:v0.14.0` | Web interface to interact with Ollama models |

Both images are pinned by tag **and digest** in
[`Ollama/docker-compose.yml`](Ollama/docker-compose.yml), so a deployment
is reproducible and only changes when the pins are updated deliberately.

Key design decisions:

- **Two phases.** Provisioning (downloading images and models, creating
  the first account) happens online, with the UI bound to localhost only.
  Normal operation is offline.
- **Air-gapped runtime** (`internal: true`) — containers cannot reach the
  LAN or the internet, and no host port is published.
- **Static IPs** on an isolated bridge — the UI is reached from the host
  browser through the bridge address.
- **NVIDIA GPU required.** Whether a model runs fully on GPU depends on
  its size versus your VRAM; check with `ollama ps` instead of assuming.
- **Telemetry and online features disabled** in configuration
  (`DO_NOT_TRACK`, `SCARF_NO_ANALYTICS`, `OFFLINE_MODE`,
  `OLLAMA_NO_CLOUD`). The network isolation is the actual guarantee; the
  flags are defence in depth.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│  HOST MACHINE (Fedora, SELinux Enforcing)           │
│                                                     │
│  ┌──────────────────────────────────────────────┐  │
│  │  Docker bridge: ollama-net (192.168.200.0/24) │  │
│  │  internal: true  ←  NO internet access        │  │
│  │                                               │  │
│  │  ┌─────────────────┐   ┌───────────────────┐ │  │
│  │  │     ollama      │   │    open-webui     │ │  │
│  │  │  192.168.200.10 │◄──│  192.168.200.20   │ │  │
│  │  │  port 11434     │   │  port 8080        │ │  │
│  │  │  NVIDIA GPU     │   │                   │ │  │
│  │  └─────────────────┘   └───────────────────┘ │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│  Access from host browser: http://192.168.200.20:8080 │
└─────────────────────────────────────────────────────┘
```

During provisioning only, an override file
([`Ollama/docker-compose.provision.yml`](Ollama/docker-compose.provision.yml))
temporarily removes the network isolation and publishes the UI on
`127.0.0.1:3000`. It is never part of the offline runtime.

---

## Prerequisites

- Linux host (developed on **Fedora 44**)
- **Docker** ≥ 26 with Docker Compose plugin
- **NVIDIA GPU** with proprietary drivers installed, and enough VRAM for
  the models you plan to run
- **NVIDIA Container Toolkit** (`nvidia-ctk`)
- SELinux in Enforcing mode (optional but recommended — see
  [SELinux section](#selinux-on-fedora))

### Verify your GPU is visible to Docker

```bash
docker run --rm --gpus all nvidia/cuda:12.0-base-ubuntu22.04 nvidia-smi
```

---

## Quick Start

### Phase 1 — Provisioning (online, once)

```bash
# 1. Clone the repository
git clone https://github.com/jpmc0805/llmstack.git
cd llmstack

# 2. Create the environment file NEXT TO the Compose file.
#    Compose reads .env from the project directory (Ollama/),
#    not from the repository root.
cp .env.example Ollama/.env
chmod 600 Ollama/.env

# 3. Edit Ollama/.env and set a strong secret key.
#    Generate one with: openssl rand -hex 32
#    The stack refuses to start while WEBUI_SECRET_KEY is unset.
nano Ollama/.env

# 4. Create the external volume for Open WebUI data (first time only)
docker volume create open-webui-data

# 5. Start WITH the provisioning override: outbound access for downloads,
#    UI published on localhost only.
cd Ollama
docker compose -f docker-compose.yml -f docker-compose.provision.yml up -d

# 6. Download your first model (example: llama3.2).
#    Pick a size that fits your VRAM.
docker exec -it ollama ollama pull llama3.2

# 7. Create the first account NOW, from this machine only:
#    http://127.0.0.1:3000
#    The first account becomes administrator. Signup is disabled in the
#    configuration, so later accounts cannot self-register.
```

### Phase 2 — Offline runtime

```bash
# 8. Stop the provisioning stack. The down/up cycle is required: Docker
#    cannot turn an existing external network into an internal one.
#    Named volumes (models and Open WebUI data) are preserved.
docker compose -f docker-compose.yml -f docker-compose.provision.yml down

# 9. Start the offline runtime (no override file).
docker compose up -d

# 10. Open the web UI from the host browser:
#     http://192.168.200.20:8080
```

### Verify the isolation

```bash
# The network must report Internal: true
docker network inspect ollama-net --format '{{.Internal}}'

# No host port may be published
docker port open-webui
docker port ollama

# A model must answer, and ollama ps shows where it is running
docker exec -it ollama ollama list
docker exec -it ollama ollama ps
```

To download another model or update images later, repeat Phase 1, then
return to Phase 2. Never leave the provisioning override running.

---

## Configuration

Sensitive values live in `Ollama/.env`, which is **never committed**
(`.gitignore` covers `.env` at any depth).

| Variable | Description | Example |
|---|---|---|
| `WEBUI_SECRET_KEY` | Session signing key for Open WebUI (required) | `openssl rand -hex 32` |

See [`.env.example`](.env.example) for the template.

Open WebUI is configured declaratively from the Compose file
(`ENABLE_PERSISTENT_CONFIG=False`): settings changed in the web UI do not
persist across restarts. Edit the Compose file if you want different
defaults.

---

## Network Design

The offline runtime uses an **internal Docker bridge network** with
static IPs:

| Component | IP | Port |
|---|---|---|
| Docker bridge gateway | `192.168.200.1` | — |
| Ollama API | `192.168.200.10` | `11434` |
| Open WebUI | `192.168.200.20` | `8080` |

> **Why no `ports:` mapping?**
> Publishing a port exposes a service on host interfaces. With
> `internal: true` the network has no NAT and no route out, so the only
> way in is from the host itself, through the bridge address. Nothing on
> the LAN can reach the UI or the Ollama API.

If `192.168.200.0/24` collides with a network you already use, change the
subnet, gateway and static IPs together in `docker-compose.yml`.

---

## Security Hardening

| Measure | Implementation |
|---|---|
| Internet isolation | `internal: true` on the Docker network in the offline runtime; provisioning override is explicit and temporary |
| No port exposure | No `ports:` in the runtime; provisioning binds `127.0.0.1:3000` only |
| Closed registration | `ENABLE_SIGNUP=False`, `DEFAULT_USER_ROLE=pending`, password validation on; first account (admin) created during provisioning from localhost |
| Required secret | `WEBUI_SECRET_KEY` via `Ollama/.env` with Compose `:?` syntax — startup fails if unset |
| Pinned images | Tag + digest pins for Ollama and Open WebUI; updates are deliberate |
| Container limits | `cap_drop: ALL`, `no-new-privileges`, PID limit, log rotation |
| Telemetry / online features off | `DO_NOT_TRACK`, `SCARF_NO_ANALYTICS`, `OFFLINE_MODE=True`, `OLLAMA_NO_CLOUD=1`, community sharing and message rating disabled |
| SELinux Enforcing | Custom policy module for NVIDIA device access (see [`selinux/`](selinux/)); compile from source preferred |

Not yet applied, pending testing on the target machine: read-only root
filesystems and non-root users. Ollama keeps its data under
`/root/.ollama`, and GPU access may need exceptions; test before claiming
them.

---

## Threat Model and Non-Goals

This stack protects your prompts, documents and models from leaving the
machine during normal operation, assuming the host itself is trusted.

It does **not** protect against:

- **A compromised host.** Root, or any local process/user that can reach
  the bridge address, can reach the UI and the unauthenticated Ollama
  API. The UI is plain HTTP on the bridge; there is no TLS.
- **Other containers** you attach to `ollama-net`. Do not attach
  untrusted workloads to this network.
- **The provisioning window.** While the override is active the
  containers have outbound access. Keep it short, create the admin
  account immediately, and verify isolation afterwards.
- **Model or image supply chain.** Pins make deployments reproducible,
  not trustworthy. Review upstream releases and advisories before
  updating.

It is a single-host, single-user setup — not a multi-user service and
not something to expose to a LAN or the internet.

---

## Updating and Backups

Back up both volumes before updating, especially Open WebUI, whose
releases can migrate its database:

```bash
docker compose down
docker run --rm -v open-webui-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/open-webui-data-backup.tgz -C /data .
docker run --rm -v ollama-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/ollama-data-backup.tgz -C /data .
```

To update: edit the image pins in `docker-compose.yml`, run Phase 1
(provisioning) so the new images download, verify the UI and a model,
then return to Phase 2 (offline). To roll back, restore the previous
pins and, if the database migrated, the volume backup.

---

## Troubleshooting

- **Compose fails with `Set WEBUI_SECRET_KEY in Ollama/.env`** — the
  `.env` file is missing, empty, or in the repository root instead of
  `Ollama/`.
- **`ollama pull` fails with a network error** — you are in the offline
  runtime. Use the provisioning override (Phase 1), then go back offline.
- **UI unreachable at `192.168.200.20:8080`** — check
  `docker compose ps`, that the network is the internal one
  (`docker network inspect ollama-net`), and that no other local network
  uses `192.168.200.0/24`. Some host firewall setups also block traffic
  to bridge addresses; allow it for this bridge only.
- **Model runs on CPU or is very slow** — the model may not fit in VRAM.
  `docker exec -it ollama ollama ps` shows the CPU/GPU split. Use a
  smaller model or quantization.
- **GPU not visible / SELinux denials on Fedora** — see
  [`selinux/README.md`](selinux/README.md) and check
  `sudo ausearch -m avc -ts recent`.

---

## SELinux on Fedora

Running Docker with NVIDIA GPUs on a system with **SELinux in Enforcing
mode** requires a custom policy module. Without it, SELinux blocks the
container's access to NVIDIA character devices (`/dev/nvidia*`).

See [`selinux/README.md`](selinux/README.md) for details. Compiling the
module from the `.te` source is preferred over installing the prebuilt
`.pp`; if you use the prebuilt package, verify its SHA-256 first.

---

## Project Structure

```
LLMStack/
├── .env.example          # Template; copy to Ollama/.env
├── .gitignore            # Excludes .env at any depth, backups, artifacts
├── README.md             # This file
├── SECURITY.md           # Scope and how to report problems
│
├── Ollama/
│   ├── docker-compose.yml            # Offline runtime (default)
│   └── docker-compose.provision.yml  # Online provisioning override
│
└── selinux/
    ├── README.md           # SELinux module explanation and install guide
    ├── ollama-nvidia2.te   # Type Enforcement source policy
    └── ollama-nvidia2.pp   # Compiled policy package (verify hash)
```

---

## Contributing

Contributions, issues, and suggestions are welcome.
Feel free to open an issue or submit a pull request.

---

## Author

**Joseph Meneses**
Business Analyst — Trade Surveillance & Market Abuse, Capital Markets.
Law and Business Administration graduate; ASIR (Network Systems
Administration).
🌍 Madrid, Spain
🔗 [GitHub Profile](https://github.com/jpmc0805)

---

## License

This project is licensed under the **MIT License**.
Feel free to use, study, modify, or adapt it for your own purposes.
See the [`LICENSE`](LICENSE) file for details.
