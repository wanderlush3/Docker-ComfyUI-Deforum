# ComfyUI + Deforum — Docker Setup

Production-ready Docker environment for **ComfyUI** with **[Deforum ComfyUI Nodes](https://github.com/XmYx/deforum-comfy-nodes)** pre-installed and full **NVIDIA GPU** support.

## Prerequisites

| Requirement | Minimum Version |
|---|---|
| Docker Engine | 20.10+ |
| Docker Compose | v2.0+ |
| NVIDIA Driver | 570+ (CUDA 13.0 compatible / Blackwell) |
| NVIDIA Container Toolkit | latest |
| GPU | RTX 5080 or other Blackwell (sm_120) GPU |

> **Tip:** Verify GPU access with `docker run --rm --gpus all nvidia/cuda:13.0.1-base-ubuntu22.04 nvidia-smi`

## Quick Start

```bash
# 1. Build and launch (first time)
docker compose up --build

# 2. Open ComfyUI in your browser
#    http://localhost:8188

# 3. Subsequent runs (detached)
docker compose up -d

# 4. Stop
docker compose down
```

## Folder Structure

```
comfyui_docker_deforum/
├── Dockerfile           # Build definition (CUDA 13.0 + PyTorch cu130)
├── docker-compose.yml   # Service, volumes, GPU config
├── .dockerignore        # Keeps build context lean
├── models/              # ← Place your .safetensors / .ckpt files here
│   ├── checkpoints/
│   ├── loras/
│   ├── vae/
│   └── ...
└── output/              # ← Generated images & videos appear here
```

Both `models/` and `output/` are **bind-mounted** to the host, so your files persist across container restarts.

## What's Included

| Component | Details |
|---|---|
| **Base Image** | `nvidia/cuda:13.0.1-devel-ubuntu22.04` |
| **PyTorch** | Stable with `cu130` wheels (CUDA 13.0 — Blackwell/sm_120 support) |
| **ComfyUI** | Latest from `comfyanonymous/ComfyUI` (cloned at build time) |
| **ComfyUI Manager** | `ltdrdata/ComfyUI-Manager` — install/update nodes from the UI |
| **Deforum** | `XmYx/deforum-comfy-nodes` + `deforum-studio` — all deps installed via `install.py` at build time |
| **System Deps** | `ffmpeg` (video gen), `git`, OpenCV runtime libs, `libsndfile1` |
| **GPU** | Full NVIDIA passthrough via `deploy.resources.reservations` |

## Adding More Custom Nodes

To add another custom node, append to the `Dockerfile` before the `EXPOSE` line:

```dockerfile
RUN git clone https://github.com/<author>/<node-repo>.git \
        custom_nodes/<node-repo> && \
    pip install --no-cache-dir -r custom_nodes/<node-repo>/requirements.txt
```

Then rebuild: `docker compose up --build`

## Troubleshooting

| Issue | Fix |
|---|---|
| `nvidia-container-cli: initialization error` | Install/update the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) |
| Models not found in ComfyUI | Place files in the correct subfolder under `./models/` (e.g., `./models/checkpoints/`) |
| Port 8188 already in use | Change the host port in `docker-compose.yml`: `"9999:8188"` |
