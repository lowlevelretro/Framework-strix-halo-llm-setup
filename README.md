# Framework-strix-halo-llm-setup (CachyOS edition)
A guide to running large language models locally on the Framework Desktop's AMD Ryzen AI Max+ 395 (Strix Halo) with 128GB of unified memory, on **CachyOS** (and Arch Linux). It covers BIOS settings, kernel and bootloader setup, ROCm, llama.cpp, Lemonade and local coding agents, so you can run 70B+ parameter models on a single APU.

## Acknowledgments

This guide builds on the excellent work of others in the Strix Halo community:

- **[kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes)**: pre-built container images with ROCm and rocWMMA optimizations
- **[pablo-ross/strix-halo-gmktec-evo-x2](https://github.com/pablo-ross/strix-halo-gmktec-evo-x2)**: Ubuntu-optimized setup guide for GMKTEC hardware
- **[Gygeek/Framework-strix-halo-llm-setup](https://github.com/Gygeek/Framework-strix-halo-llm-setup)**: the Ubuntu guide for the Framework Desktop that this Arch/CachyOS edition is adapted from

## Tested Hardware and Software

| Item | Version |
|------|---------|
| **System** | Framework Desktop, Ryzen AI Max+ 395, 128GB |
| **OS** | CachyOS (rolling, Arch-based) |
| **Kernel** | `linux-cachyos` 7.3.8 (also installed: `linux-cachyos-lts` 6.18.67) |
| **Bootloader** | Limine 12.11.3 (CachyOS default), with notes for GRUB and systemd-boot |
| **ROCm** | 10.2 (Arch / CachyOS repos) |
| **llama.cpp** | build 13358, built from source with the ROCm (HIP) backend |

Last tested December 2026.

Plain Arch Linux should work the same way. Where CachyOS differs, the guide says so.

## Overview

The AMD Ryzen AI Max+ 395 (codenamed "Strix Halo") can run large language models locally on its integrated Radeon 8060S GPU, using up to ~120GB of shared system memory.

### What Makes This Hardware Special

- **128GB unified memory:** Unlike discrete GPUs with fixed VRAM, Strix Halo shares system RAM with the GPU via GTT (Graphics Translation Table).
- **~115–120GB available for LLM inference:** once configured, you can load models that would otherwise need several high-end GPUs.
- **gfx1151 architecture:** RDNA 3.5 with 40 compute units and rocWMMA support for fast matrix operations.

### Why Arch / CachyOS Is Easier

- Current kernels out of the box, with no PPAs or mainline kernel installs.
- ROCm, Ollama (ROCm and Vulkan builds), podman and distrobox are all in the official repos.
- `/dev/kfd` and `/dev/dri/renderD*` already have the right permissions, so no custom udev rules are needed.

### Performance Expectations

Measured on the tested system above with llama.cpp's ROCm backend (see [Phase 6.4](#64-run-a-benchmark)):

| Model | Token generation | Prompt processing |
|-------|------------------|-------------------|
| Llama-2-7B Q4_K_M (ROCm) | ~49 t/s | ~1,500 t/s |
| Llama-2-7B Q4_K_M (Vulkan) | ~52 t/s | ~1,534 t/s |
| 70B models (Q4) | not yet measured | not yet measured |

A 70B Q4 model (~40GB) fits entirely in memory. Token generation is limited by memory bandwidth, so expect it to be much slower than the 7B model.

---

## Prerequisites

- **Hardware:** a system with an AMD Ryzen AI Max+ 395 (e.g., Framework Desktop)
- **OS:** an up-to-date Arch Linux or CachyOS install (`sudo pacman -Syu`)
- **BIOS access:** required for the initial configuration

Check what you have:

```bash
grep -m1 'model name' /proc/cpuinfo        # AMD RYZEN AI MAX+ 395 w/ Radeon 8060S
uname -r                                   # 6.16.9 or newer
bootctl status 2>/dev/null | grep Product  # which bootloader you're using
```

---

## Phase 1: BIOS Configuration

Before configuring the OS, set these BIOS options:

### 1.1 Set VRAM to 512MB

Navigate to: `Integrated Graphics` → `UMA Frame Buffer Size` → `512MB`

> **Note:** This is only the display framebuffer. The compute memory (GTT) is configured separately and can use most of your system RAM. Check the current value with:
> `cat /sys/class/drm/card*/device/mem_info_vram_total` (536870912 = 512MB)

### 1.2 Disable IOMMU (Optional)

Find the IOMMU setting and set it to `Disabled`.

- Gives roughly a 6% improvement in memory reads
- Only enable it if you need VFIO/GPU passthrough later

> **Note:** You can skip this BIOS step. The `amd_iommu=off` kernel parameter in [Phase 2.2](#22-raise-the-gpu-memory-limit-gtt) turns the IOMMU off at boot instead, and is easier to undo. To check whether the IOMMU is active:
> `ls /sys/class/iommu/` (empty = off; an entry such as `ivhd0` = on)

### 1.3 Power Mode (No Action Needed)

On the Framework Desktop, the BIOS has no TDP setting. Framework sets the Ryzen AI Max+ 395 to about 120W sustained (140W boost), and the board and cooler are designed for that. So you have nothing to do in the BIOS here.

---

## Phase 2: Kernel and Boot Configuration

### 2.1 Verify Kernel Version

Kernel 6.16.9 or later is required for full memory access:

```bash
uname -r
```

Both CachyOS kernels (`linux-cachyos` and `linux-cachyos-lts`) and Arch's `linux` package are well past this.

### 2.2 Raise the GPU Memory Limit (GTT)

By default the kernel lets the GPU use only **half** of system RAM (~64GB on a 128GB machine):

```bash
cat /sys/class/drm/card*/device/mem_info_gtt_total   # ~67000000000 = 64GB (default)
cat /sys/module/ttm/parameters/pages_limit           # ~16400000 pages = 64GB
```

Raising it takes **two** kernel parameters. `amdgpu.gttsize` (in MB) sets the GTT size, and `ttm.pages_limit` (in 4KiB pages) lets the memory manager actually hand out that much. With only `gttsize`, the TTM limit can still cap you at 64GB.

```
amd_iommu=off amdgpu.gttsize=117760 ttm.pages_limit=30146560
```

- `amd_iommu=off`: disables IOMMU for reduced latency
- `amdgpu.gttsize=117760`: ~115GB of GTT
- `ttm.pages_limit=30146560`: the same amount in pages (`117760 × 256`)

See the [GTT Memory Reference](#gtt-memory-reference) for other sizes.

#### CachyOS with Limine (default)

Add the parameters to the end of the `KERNEL_CMDLINE` line in `/etc/default/limine`:

```bash
sudo nano /etc/default/limine
```

```
KERNEL_CMDLINE[default]+="quiet nowatchdog splash rw rootflags=subvol=/@ root=UUID=... amd_iommu=off amdgpu.gttsize=117760 ttm.pages_limit=30146560"
```

Keep your existing `root=UUID=...` and other options. Only add the three new ones.

Or skip the editor: this one-liner appends the parameters to the existing line, keeps a backup at `/etc/default/limine.bak`, and prints the result so you can check it:

```bash
sudo sed -i.bak '/^KERNEL_CMDLINE\[default\]/ s/"$/ amd_iommu=off amdgpu.gttsize=117760 ttm.pages_limit=30146560"/' /etc/default/limine
grep KERNEL_CMDLINE /etc/default/limine
```

If the line looks wrong, restore it with `sudo cp /etc/default/limine.bak /etc/default/limine`.

Then regenerate the boot entries and reboot. The new settings take effect only after the reboot:

```bash
sudo limine-update
sudo reboot
```

#### GRUB

Add the parameters to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, then:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo reboot
```

#### systemd-boot

Add the parameters to the `options` line of your entry in `/boot/loader/entries/*.conf`. On CachyOS with `sdboot-manage`, add them to `LINUX_OPTIONS` in `/etc/sdboot-manage.conf` and run `sudo sdboot-manage gen`. Then reboot.

### 2.3 Verify Configuration After Reboot

```bash
# Check the boot parameters were applied
cat /proc/cmdline | grep -oE "amd_iommu=off|amdgpu.gttsize=[0-9]+|ttm.pages_limit=[0-9]+"

# Check the IOMMU is off (should print nothing)
ls /sys/class/iommu/

# Check the GTT allocation (with gttsize=117760: 123480309760 = ~115GB)
cat /sys/class/drm/card*/device/mem_info_gtt_total

# Check the TTM limit (should match ttm.pages_limit: 30146560)
cat /sys/module/ttm/parameters/pages_limit
```

---

## Phase 3: GPU Access

On Arch, systemd's udev rules already give `/dev/kfd` and `/dev/dri/renderD*` the right permissions, so you don't need any custom udev rules. Check them:

```bash
ls -la /dev/kfd /dev/dri/renderD*
```

Add yourself to the GPU groups:

```bash
sudo usermod -aG video,render $USER
```

Reboot for the group change to take effect, then confirm with `id -nG` in a new terminal.

> **Note:** Logging out and back in may not be enough. The user service manager (`systemd --user`) can keep running across a logout, and on a Wayland desktop terminals are often started through it, so they keep the old group list. A reboot always works. For a quick test without rebooting, `newgrp render` gives the new group to just that terminal.

---

## Phase 4: ROCm Installation

### Option A: ROCm from the Arch Repos (Native)

```bash
sudo pacman -S rocm-hip-sdk rocminfo rocm-smi-lib rocwmma
```

On CachyOS, pacman will use the `znver4`-optimized builds where they exist.

This is about a 6.4 GiB download (ROCm 10.2 as of December 2026).

ROCm installs to `/opt/rocm`. The packages also install `/etc/profile.d/rocm.sh`, which adds `/opt/rocm/bin` to your PATH at login, so open a new terminal (or log in again) and `rocminfo` should be found. Only if it still isn't, add it yourself:

```bash
echo 'export PATH=$PATH:/opt/rocm/bin' >> ~/.bashrc
source ~/.bashrc
```

### Option B: Container with Pre-configured ROCm

> **Unexplored:** This option hasn't been tested for this guide yet; Option A is the tested path. The image tag below is out of date (current ROCm is 10.2), so check the toolbox repo before using it.

kyuz0's toolbox images provide tuned ROCm builds with rocWMMA and a pre-built llama.cpp, kept separate from your system:

```bash
sudo pacman -S podman distrobox
```

```bash
distrobox create llama-rocm \
  --image docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-6.4.4-rocwmma \
  --additional-flags "--device /dev/dri --device /dev/kfd --group-add video --group-add render"
```

> Image tags change as ROCm moves on. Check [kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes) for the current list, including Vulkan variants.

### 4.1 Verify ROCm

```bash
rocminfo | grep -E "Agent|Name:|Marketing"
```

The output should list the CPU (Agent 1) and the GPU (Agent 2: `gfx1151`).

---

## Phase 5: Running Models

There are four routes. Options 1 and 4 are the easiest; Option 3 is the most tunable.

### Option 1: Ollama (Easiest)

Ollama is in the official repos with ROCm and Vulkan builds:

```bash
sudo pacman -S ollama-rocm        # or: ollama-vulkan
sudo systemctl enable --now ollama
ollama run llama3.1:8b
```

### Option 2: llama.cpp in the Container

> **Unexplored:** This uses the container from Phase 4 Option B, which hasn't been tested for this guide yet.

```bash
distrobox enter llama-rocm
llama-cli --version
```

### Option 3: Build llama.cpp from Source

llama.cpp isn't in the official repos, so build it yourself. You can use either backend, or both in separate build folders.

**ROCm / HIP backend** (needs Option A from Phase 4):

```bash
sudo pacman -S --needed base-devel cmake git curl

git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp

HIPCXX="$(hipconfig -l)/clang" HIP_PATH="$(hipconfig -R)" \
cmake -B build-hip -S . \
  -DGGML_HIP=ON \
  -DAMDGPU_TARGETS="gfx1151" \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build-hip --config Release -j$(nproc)
```

> **Note:** Older guides also pass `-DGGML_HIP_ROCWMMA_FATTN=ON`. llama.cpp removed that option in July 2026, so it now does nothing. On a 32-thread Ryzen AI Max+ 395 the build takes about 3 minutes. If `hipconfig` isn't found, open a new terminal so `/etc/profile.d/rocm.sh` adds `/opt/rocm/bin` to your PATH.

Check that llama.cpp sees the GPU with the full GTT size from Phase 2:

```bash
./build-hip/bin/llama-cli --list-devices
# ROCm0: AMD Radeon 8060S Graphics (117760 MiB, ... free)
```

**Vulkan backend** (uses the Mesa RADV driver CachyOS already ships; no ROCm needed):

```bash
sudo pacman -S --needed base-devel cmake git curl vulkan-headers shaderc

cmake -B build-vulkan -S . -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-vulkan --config Release -j$(nproc)
./build-vulkan/bin/llama-cli --list-devices
# Vulkan0: AMD Radeon 8060S Graphics (RADV STRIX_HALO) (118272 MiB, ... free)
```

The binaries end up in `build-*/bin/`. Benchmark both backends on your models: Vulkan is often competitive with ROCm on Strix Halo, especially for token generation.

### Option 4: Lemonade (AMD's Local AI Server)

[Lemonade](https://github.com/lemonade-sdk/lemonade) is AMD's open-source server for running models on AMD hardware. It builds on llama.cpp and adds a model manager and web UI. It's the main option with Strix Halo-specific backends (llama.cpp ROCm and Vulkan forks, experimental vLLM for `gfx1151`), and the only one here that can use the **NPU** on Linux (through FastFlowLM, the optional `fastflowlm` package).

```bash
sudo pacman -S lemonade-server
sudo systemctl enable --now lemond    # the service doesn't start on its own
```

- **Web UI:** http://localhost:13305
- **OpenAI-compatible API:** `http://localhost:13305/v1` (`/api/v1` also works). Use this address in tools like opencode or Hermes Agent.
- **Desktop app (optional):** `sudo pacman -S lemonade-desktop`. The web UI is more reliable: on our test system the desktop app sometimes displayed response text incorrectly.

> **Note:** Lemonade runs as its own `lemonade` system user and keeps its models in `/var/lib/lemonade`, separate from `~/models`. A model downloaded in Lemonade isn't visible to your llama.cpp builds, and vice versa.

---

## Phase 6: Download Models and Run Inference

### 6.1 Set Up a Model Directory

```bash
mkdir -p ~/models
```

### 6.2 Download a Model

`curl` is enough for a single file and needs nothing extra installed:

```bash
# Example: Llama-2-7B (4.1 GB), for comparison with the benchmark table
curl -fL -o ~/models/llama-2-7b.Q4_K_M.gguf \
  https://huggingface.co/TheBloke/Llama-2-7B-GGUF/resolve/main/llama-2-7b.Q4_K_M.gguf
```

For browsing repos or downloading many files, the Hugging Face CLI is also available (`sudo pacman -S python-huggingface-hub`, then `hf download <repo> <file> --local-dir ~/models`).

### 6.3 Run Inference

Run these from `~/dev/llama.cpp/build-hip/bin/` (or wherever you built llama.cpp), or add that folder to your PATH. Use `llama-completion` for a one-off prompt; `llama-cli` is now an interactive chat.

```bash
./llama-completion \
  -m ~/models/llama-2-7b.Q4_K_M.gguf \
  -lm none \
  -ngl 99 \
  -no-cnv \
  -p "Explain quantum computing in simple terms:" \
  -n 256
```

**Critical flags:**
- `-lm none`: loads the model without memory-mapping it. This replaces the old `--no-mmap` flag, which current llama.cpp no longer accepts.
- `-ngl 99`: offloads all layers to the GPU (use a high number)

### 6.4 Run a Benchmark

```bash
./llama-bench \
  -m ~/models/llama-2-7b.Q4_K_M.gguf \
  -lm none \
  -ngl 99 \
  -p 512 \
  -n 128
```

Measured on a Framework Desktop (128GB) with ROCm 10.2 and llama.cpp build 13358, December 2026:

| Test | ROCm (HIP) | Vulkan (RADV) |
|------|------------|---------------|
| Prompt processing (pp512) | ~1,500 t/s | ~1,534 t/s |
| Token generation (tg128) | ~49 t/s | ~52 t/s |

On this model Vulkan was slightly faster at both, by about 2% for prompts and 7% for generation. Results vary by model, so benchmark both on the models you actually use. To benchmark the Vulkan build, run the same command from `build-vulkan/bin/`.

Turning on flash attention (`-fa 1`) made no measurable difference for this model.

> **Note:** Older guides use `--no-mmap` (llama-cli) and `-mmp 0` (llama-bench). Both were replaced by `-lm none`.

---

## Phase 7: Coding Agents (opencode and Hermes Agent)

[opencode](https://opencode.ai) and [Hermes Agent](https://github.com/NousResearch/hermes-agent) can both use a local model through Lemonade's OpenAI-compatible API ([Phase 5, Option 4](#option-4-lemonade-amds-local-ai-server)). Both connect to the same server, so one loaded model serves both.

### 7.1 Pick and Load a Model

Agents need a model that supports **tool calling** (Llama-2-7B doesn't) and a large context window (Hermes requires at least 64K). Tested choice: `Qwen3.6-35B-A3B-MTP-GGUF` from Lemonade's catalog (22 GB, mixture-of-experts with multi-token prediction):

```bash
lemonade pull Qwen3.6-35B-A3B-MTP-GGUF
lemonade load Qwen3.6-35B-A3B-MTP-GGUF
lemonade status    # Ctx column should show 262144
```

Lemonade loads it with a 256K context and `--jinja` (needed for tool calls), so no extra settings are needed. On the tested system it generated **~94-102 t/s** through Lemonade's Vulkan backend, with tool calls working.

For more capability at lower speed, `gpt-oss-120b-GGUF` (63 GB) is also in the catalog.

### 7.2 Install the Agents

Both are in the CachyOS repos:

```bash
sudo pacman -S opencode hermes-agent
```

### 7.3 Connect opencode

The quickest way is to let Lemonade write the config and launch opencode:

```bash
lemonade launch opencode -m Qwen3.6-35B-A3B-MTP-GGUF
```

This creates `~/.config/opencode/opencode.json` with a `Lemonade` provider at `http://127.0.0.1:13305/v1`. It lists only models already downloaded at the time and limits each to 40K context, so if you add a model later, add it to the `models` list yourself with its real context:

```json
"Qwen3.6-35B-A3B-MTP-GGUF": {
  "name": "Qwen3.6-35B-A3B-MTP-GGUF (local)",
  "limit": { "context": 262144, "output": 32768 }
}
```

Set it as the default with a top-level `"model": "Lemonade/Qwen3.6-35B-A3B-MTP-GGUF"`, then check with `opencode models | grep Lemonade`.

### 7.4 Connect Hermes Agent

Run `hermes model` and choose **Custom endpoint** with `http://localhost:13305/v1` and no API key. Or set it directly:

```bash
hermes config set model.provider custom
hermes config set model.base_url http://localhost:13305/v1
hermes config set model.default Qwen3.6-35B-A3B-MTP-GGUF
hermes config set model.context_length 262144
```

### 7.5 Test Both

```bash
hermes -z "Reply with exactly: Hermes is connected to Lemonade."
opencode run "List the files in this directory."
```

Both should answer, and opencode should show a tool call (such as `→ Read`) before its answer.

---

## Monitoring

```bash
sudo pacman -S amdgpu_top nvtop
```

```bash
amdgpu_top             # detailed AMD GPU usage, including GTT
nvtop                  # top-style view, works with AMD
watch -n 1 rocm-smi    # if ROCm is installed
```

### Check Memory Allocation

```bash
cat /sys/class/drm/card*/device/mem_info_gtt_total   # GTT total
cat /sys/class/drm/card*/device/mem_info_gtt_used    # GTT used
```

---

## Troubleshooting

### Only ~64GB of GTT visible after setting `amdgpu.gttsize`

**Cause:** `ttm.pages_limit` wasn't raised as well.

**Fix:** Add `ttm.pages_limit` to the kernel command line (see Phase 2.2), then check `cat /sys/module/ttm/parameters/pages_limit`.

### Kernel parameters didn't apply (Limine)

**Fix:** Make sure you ran `sudo limine-update` after editing `/etc/default/limine`, then check `cat /proc/cmdline`.

### "HSA_STATUS_ERROR_OUT_OF_RESOURCES" when running rocminfo

**Cause:** Your user can't access the GPU devices.

**Fix:** Make sure you're in the `render` and `video` groups (`id -nG`), then log out and back in.

### rocminfo/rocm-smi: command not found

**Fix:** Add `/opt/rocm/bin` to your PATH (see Phase 4).

### Only ~15GB VRAM visible

**Cause:** The kernel is too old.

**Fix:** Update to kernel 6.16.9 or later (`sudo pacman -Syu`).

### Slow model loading

**Fix:** Add `-lm none` (older llama.cpp builds: `--no-mmap`).

### Container can't access GPU

**Fix:** Check the device permissions with `ls -la /dev/kfd /dev/dri/`, and check that `--device /dev/dri --device /dev/kfd` was passed when the container was created.

### "invalid argument: --no-mmap" or "-mmp"

**Cause:** Current llama.cpp replaced both flags with `-lm/--load-mode`.

**Fix:** Use `-lm none` with `llama-completion`, `llama-cli` and `llama-bench`.

---

## GTT Memory Reference

| `amdgpu.gttsize` (MB) | `ttm.pages_limit` (pages) | Usable for Models |
|-----------------------|---------------------------|-------------------|
| 65536 (default) | 16777216 | ~64 GB |
| 117760 | 30146560 | ~115 GB |
| 122880 | 31457280 | ~120 GB |

`ttm.pages_limit` = `gttsize` × 256 (MB to 4KiB pages). Leave at least ~8GB for the OS; the kernel reports ~125GB total on a 128GB system.

---

## Understanding APU Memory Architecture

Unlike discrete GPUs with dedicated VRAM, the Ryzen AI Max uses **unified memory**:

```
┌─────────────────────────────────────────┐
│           128GB System RAM              │
├─────────────────────────────────────────┤
│  CPU Available  │  GTT (GPU Compute)    │
│    ~8-13 GB     │     ~115-120 GB       │
└─────────────────────────────────────────┘
```

- The **VRAM** shown in tools (~512MB) is only the display framebuffer
- **GTT** is what matters for LLM inference
- Memory is shared dynamically: unused GTT is available to the CPU

---

## Useful Resources

- [llama.cpp GitHub](https://github.com/ggml-org/llama.cpp)
- [ROCm Documentation](https://rocm.docs.amd.com/)
- [ArchWiki: GPGPU (ROCm)](https://wiki.archlinux.org/title/GPGPU)
- [CachyOS Wiki](https://wiki.cachyos.org/)
- [kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes): pre-built container images with rocWMMA
- [pablo-ross/strix-halo-gmktec-evo-x2](https://github.com/pablo-ross/strix-halo-gmktec-evo-x2): Ubuntu-optimized setup for GMKTEC
- [Gygeek/Framework-strix-halo-llm-setup](https://github.com/Gygeek/Framework-strix-halo-llm-setup): the original Ubuntu guide for the Framework Desktop

---

## System Info Script

Save this script to quickly gather your system details:

```bash
#!/bin/bash
echo "=== LLM Server Quick Status ==="
echo "OS: $(. /etc/os-release; echo $NAME)"
echo "Kernel: $(uname -r)"
echo "ROCm: $(pacman -Q rocm-core 2>/dev/null | cut -d' ' -f2 || echo 'Not installed')"
echo "GTT: $(awk '{printf "%.1f GB", $1/1024^3}' /sys/class/drm/card*/device/mem_info_gtt_total 2>/dev/null | head -1)"
echo "TTM pages_limit: $(cat /sys/module/ttm/parameters/pages_limit)"
echo "GPU: $(rocminfo 2>/dev/null | grep "Marketing Name:" | grep -v CPU | head -1 | cut -d: -f2 | xargs)"
echo "Cmdline: $(grep -oE 'amd_iommu=off|amdgpu.gttsize=[0-9]+|ttm.pages_limit=[0-9]+' /proc/cmdline | xargs)"
echo "Containers: $(distrobox list 2>/dev/null | tail -n +2 | wc -l)"
```
