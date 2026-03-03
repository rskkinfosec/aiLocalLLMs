# Ollama Docker Demo with Open WebUI

A complete Docker setup for running Ollama with a web interface using Open WebUI. This setup allows you to interact with local LLM models through a user-friendly web application.

## Prerequisites

- Docker and Docker Compose installed
- **NVIDIA GPU** with drivers installed (tested with RTX 5060, 8GB VRAM)
- **GPU enabled in Docker Desktop**: Settings → AI → Enable GPU-backed inference
- Models available at `F:\AI\ollama\models\` directory
- Ports 3000 and 11434 available on your system

## Quick Start

### Start the application freshly:

```powershell
docker compose up
```

This will:
- Start the Ollama service on port `11434`
- Start the Open WebUI service on port `3000`
- Mount your local models from `F:\AI\ollama\models\`

### Access the application:

- **Web UI**: http://localhost:3000
- **Ollama API**: http://localhost:11434

## Services

### 1. Ollama Service
- **Container Name**: `ollama-demo`
- **Port**: 11434
- **Image**: `ollama/ollama`
- **Features**:
  - **NVIDIA GPU acceleration** via CUDA (full GPU offload)
  - Flash Attention optimization enabled (`OLLAMA_FLASH_ATTENTION=1`)
  - All model layers offloaded to GPU (`OLLAMA_NUM_GPU=999`)
  - Auto-detects available models from mounted volume
  - Quantized models (Q4_K_M) for optimal VRAM usage

### 2. Open WebUI Service
- **Container Name**: `open-webui`
- **Port**: 3000
- **Image**: `ghcr.io/open-webui/open-webui:latest`
- **Features**:
  - User-friendly chat interface
  - Model selection and management
  - Persistent data storage

## Common Commands

### View Logs

View all logs:
```powershell
docker compose logs
```

View specific service logs:
```powershell
docker compose logs ollama-demo
docker compose logs open-webui
```

Follow logs in real-time:
```powershell
docker compose logs -f
```

### Restart Services

Restart only Ollama (after config changes):
```powershell
docker compose restart ollama-demo
```

Restart only Open WebUI:
```powershell
docker compose restart open-webui
```

Restart both services:
```powershell
docker compose restart
```

Recreate and restart (if you changed environment variables):
```powershell
docker compose up -d ollama-demo open-webui
```

### Stop Services

Stop all services (keeps data):
```powershell
docker compose stop
```

Stop specific service:
```powershell
docker compose stop ollama-demo
docker compose stop open-webui
```

### Shutdown Properly

Stop and remove containers (keeps volumes/data):
```powershell
docker compose down
```

Complete cleanup (removes containers, networks, and volumes):
```powershell
docker compose down -v
```

## Configuration

### Ollama Environment Variables

- `OLLAMA_HOST=0.0.0.0:11434` - Listen on all interfaces
- `OLLAMA_FLASH_ATTENTION=1` - Enable flash attention optimization
- `OLLAMA_NUM_GPU=999` - Offload all model layers to GPU
- `NVIDIA_VISIBLE_DEVICES=all` - Expose all GPUs to container
- `NVIDIA_DRIVER_CAPABILITIES=compute,utility` - Enable CUDA compute in container

### GPU Configuration

GPU access is configured via `deploy.resources.reservations.devices` in `docker-compose.yml`:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```

> **Important**: When changing GPU settings, always do `docker compose down` then `docker compose up -d`.
> A simple `restart` does not reattach GPU devices.

### Mounted Volumes

- **Ollama Models**: `F:\AI\ollama\models` → `/root/.ollama/models`
- **Ollama Data**: `ollama_demo_data` volume → `/root/.ollama`
- **WebUI Data**: `webui_data` volume → `/app/backend/data`

## Troubleshooting

### GPU Not Detected

If Ollama logs show `id=cpu` instead of `id=cuda`:

**Step 1**: Verify GPU works in Docker (optional one-time test):
```powershell
docker run --rm --gpus all ubuntu nvidia-smi
```
> Note: This pulls the `ubuntu` image (~30MB) just to test GPU passthrough. It is **not required** for Ollama to use the GPU — it's only a diagnostic tool. You can delete it afterward with `docker rmi ubuntu`.

**Step 2**: Ensure Docker Desktop has GPU enabled:
- Open **Docker Desktop** → **Settings** → **AI**
- Check **Enable Docker Model Runner**
- Check **Enable GPU-backed inference**

**Step 3**: The docker-compose.yml must have the `deploy` section:
```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```
Along with these environment variables:
```yaml
environment:
  - NVIDIA_VISIBLE_DEVICES=all
  - NVIDIA_DRIVER_CAPABILITIES=compute,utility
  - OLLAMA_NUM_GPU=999
```

**Step 4**: Always fully recreate the container (not just restart):
```powershell
docker compose down
docker compose up -d
```
> **Critical**: `docker compose restart` does NOT reattach GPU devices. You must `down` + `up`.

**Step 5**: Verify GPU is active:
```powershell
docker compose logs ollama-demo | Select-String "inference compute"
```
- `library=CUDA` = GPU is being used ✅
- `library=cpu` = falling back to CPU ❌
- Expected: `id=GPU-... library=CUDA compute=12.0 name=CUDA0 description="NVIDIA GeForce RTX 5060" total="8.0 GiB"`

### Port Already in Use

If ports 3000 or 11434 are already in use, modify `docker-compose.yml`:

```yaml
ports:
  - "3001:8080"  # Change 3000 to 3001
```

### Models Not Showing

Ensure the models directory structure is correct:
```
F:\AI\ollama\models\
├── blobs/
├── manifests/
```

If models still don't appear:
```powershell
docker compose restart ollama-demo
```

### WebUI Not Responding

1. Wait 1-2 minutes for initialization on first run
2. Check logs: `docker compose logs open-webui`
3. Verify Ollama is running: `docker compose logs ollama-demo`
4. Restart both services: `docker compose restart`

### Check Running Containers

```powershell
docker compose ps
```

## First Time Usage

1. Open Web UI at http://localhost:3000
2. Create your first user account (first user becomes admin)
3. Navigate to settings to select/manage models
4. Models from your mounted directory should be available automatically
5. Start chatting!

## Performance Notes

- **GPU acceleration**: NVIDIA RTX 5060 (8GB VRAM) via CUDA
- **Flash Attention** enabled for faster inference
- **Full GPU offload**: All model layers loaded into VRAM (`OLLAMA_NUM_GPU=999`)
- **Quantized models** (Q4_K_M): ~4x smaller than full precision, fits in 8GB VRAM
- Models are cached in volumes for quick reuse
- Initial setup may take time while Docker pulls images

### Verify GPU is Active

```powershell
docker compose logs ollama-demo | Select-String "inference compute"
```

Look for:
- `library=CUDA` = GPU is being used ✅
- `library=cpu` = falling back to CPU ❌

### Check Model Quantization

List all available models:
```powershell
docker compose exec ollama-demo ollama list
```

Show detailed info for a specific model (architecture, parameters, quantization):
```powershell
docker compose exec ollama-demo ollama show llama3.2:latest
docker compose exec ollama-demo ollama show mistral:7b-instruct
```

Look for `quantization: Q4_K_M` to confirm optimized model.
