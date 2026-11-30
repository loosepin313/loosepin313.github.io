---
title: Building llama.cpp for two MI50 cards with the ROCm nightly on Rocky Linux 10
date: 2026-11-30 08:00:00 +0000
categories: [linux, ai, gpu]
---

I put two AMD Instinct MI50 16 GB cards in a spare box and called it `rumble`. Both cards came from AliExpress as used parts. The goal was a local llama.cpp server that serves a real model. The build took an hour. The part that ate a day was ROCm.

The MI50 is `gfx906`. AMD deprecated that architecture years ago. Current ROCm packages drop the expensive part: the pre-compiled rocBLAS kernels for gfx906. Without them, llama.cpp fails on newer models with a message that tells you nothing.

```
rocBLAS error from hip error code: 'hipErrorInvalidDeviceFunction':98
```

Two open llama.cpp issues report exactly this on MI50 hardware. The fix is not a patch and not a flag. It is a different ROCm source: the TheRock nightly tarball, which builds gfx906 on purpose.

---

## The box

| Item | Value |
|---|---|
| Board | ASUS TUF B450M-PRO GAMING |
| CPU | Ryzen 5 3400G, 4c/8t |
| RAM | 62 GB |
| GPUs | 2x AMD Instinct MI50 16 GB, `gfx906:sramecc+:xnack-` |
| OS | Rocky Linux 10.3 |
| ROCm | 10.1 nightly at `/opt/rocm` |
| llama.cpp | b12844, HIP backend, `GPU_TARGETS=gfx906` |

One warning before you size anything. `lspci` prints "MI50 32GB" for both the 16 GB and the 32 GB cards, because that string comes from the PCI ID. Trust `rocm-smi`:

```bash
rocm-smi --showmeminfo vram      # 17163091968 bytes = 16 GB
```

---

## Step 1 — Install the nightly ROCm

The gfx906 nightly tarballs live in AMD's TheRock tarball index:

```
https://nightly.repo.amd.com/rocm/core/tarball/?arch=gfx906
```

The files are named `therock-dist-linux-gfx906-<version>a<YYYYMMDD>.tar.gz`. rumble runs a 10.1.0 nightly from late August 2026. A direct download looks like this:

```bash
cd /tmp
curl -LO https://nightly.repo.amd.com/rocm/core/tarball/therock-dist-linux-gfx906-10.1.0a20260823.tar.gz
```

Expect about 2.1 GB. Extract it to `/opt/rocm`:

```bash
sudo mkdir -p /opt/rocm
sudo tar xzf therock-dist-linux-gfx906-10.1.0a20260823.tar.gz -C /opt/rocm
```

The tarball unpacks as a flat tree (`lib/`, `bin/`, `include/`), so no extra directory layer appears.

Verify the three things that matter, in this order:

```bash
cat /opt/rocm/.info/version                 # 10.1.0
ls /opt/rocm/lib/rocblas/library/           # must contain a gfx906 directory
ls /opt/rocm/lib/rocblas/library/gfx906 | wc -l
```

That last check is the whole point of this post. If the `gfx906` directory is missing or empty, every newer model crashes through rocBLAS. This holds no matter which llama.cpp build you use. On rumble the directory holds about 200 kernel files.

Then confirm the runtime sees both cards:

```bash
/opt/rocm/bin/hipcc --version    # HIP version: 7.16.26332
/opt/rocm/bin/rocminfo | grep gfx906
```

`rocminfo` should list `gfx906:sramecc+:xnack-` twice, once per card.

---

## Step 2 — Put ROCm on PATH before you build

The nightly does not install profile scripts. A plain login shell has no `/opt/rocm/bin`, so CMake configures a CPU-only build and never tells you. Add it first:

```bash
export PATH=/opt/rocm/bin:$PATH
which hipcc          # /opt/rocm/bin/hipcc
```

Make it permanent:

```bash
echo 'export PATH=/opt/rocm/bin:$PATH' | sudo tee /etc/profile.d/rocm.sh
sudo chmod 644 /etc/profile.d/rocm.sh
```

The failure mode is quiet. If `hipcc` is not on PATH, CMake skips the HIP backend. You get a working binary that runs on the CPU at about 4 tokens per second. Check the configure output for `GGML_HIP` before you wait for a long compile.

---

## Step 3 — Build llama.cpp

Enable the extra repositories first. EPEL and CRB both carry build dependencies, and CRB is off by default. `crb enable` is the Rocky 10 shortcut. On older releases, use `dnf config-manager --set-enabled crb`.

```bash
sudo dnf install -y epel-release
sudo crb enable
dnf repolist | grep -E "crb|epel"        # both must say enabled
```

Then the build packages:

```bash
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y cmake git curl tar libcurl-devel ninja-build
sudo usermod -aG render,video $USER     # then re-login
```

Use the package name `ninja-build`, not `ninja`. The binary is `ninja`, but the RPM is `ninja-build`. `dnf install ninja` fails with `No match for argument: ninja`, and because `dnf` runs one transaction, that failure also cancels the rest of the line. You lose `cmake` as well and get no cmake at all.

Build:

```bash
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
cmake -B build \
  -DGGML_HIP=ON \
  -DGPU_TARGETS=gfx906 \
  -DCMAKE_BUILD_TYPE=Release \
  -DLLAMA_CURL=ON
cmake --build build -j$(nproc)
```

Two flags deserve a comment:

- `-DGPU_TARGETS=gfx906` builds kernels for this card only. A multi-arch build wastes half an hour on targets you cannot use.
- Do **not** set `-DGGML_HIP_ROCWMMA_FATTN=ON`. rocWMMA needs matrix cores, and gfx906 has none. Flash attention on this architecture uses the native kernels instead.

Install:

```bash
sudo cmake --install build
```

That puts the binaries in `/usr/local/bin` and the shared libraries in `/usr/local/lib64`.

---

## Step 4 — Tell the loader where the libraries live

Two library directories now matter: `/usr/local/lib64` for the llama.cpp shared libraries, and `/opt/rocm/lib` for rocBLAS and the HIP runtime. The nightly tarball adds no loader configuration, so add one file:

```bash
sudo tee /etc/ld.so.conf.d/llama.cpp.conf <<'EOF'
/usr/local/lib64/
/opt/rocm/lib/
EOF
sudo ldconfig
```

Confirm it worked:

```bash
ldconfig -p | grep -E "librocblas|libamdhip64"
ldd /usr/local/bin/llama-server | grep -E "rocblas|not found"
```

Without this step, `llama-server` starts in your shell and fails inside systemd. The service does not inherit your environment. Do not rely on the rpath that CMake bakes into the binary. Make the paths explicit, and the service behaves the same as your shell.

---

## Step 5 — Pick a model that fits 32 GB of VRAM

Two 16 GB cards give 32.7 GB total. llama.cpp splits a model across both cards with `--split-mode layer`, which is the default.

I chose `unsloth/Qwen3.8-27B-GGUF` at **UD-Q6_K_XL** (25.30 GB). Qwen3.8-27B is a dense 27.32B DeltaNet hybrid: 64 layers, of which only 16 hold a KV cache. That is why a 128K context fits in 32 GB once you quantise the KV cache.

| Quant | File | Fits 2x16 GB? |
|---|---|---|
| UD-Q4_K_XL | 17.66 GB | yes, about 10 GB spare |
| UD-Q5_K_XL | 20.98 GB | yes, about 7 GB spare |
| **UD-Q6_K_XL** | **25.30 GB** | **yes, 1.9 GB spare at 128K with q4_0 KV** |
| Q8_0 | 29.05 GB | no, buffers push it over |

Download the model and the vision projector, then check them against Hugging Face:

```bash
mkdir -p ~/models && cd ~/models
curl -L -O https://huggingface.co/unsloth/Qwen3.8-27B-GGUF/resolve/main/Qwen3.8-27B-UD-Q6_K_XL.gguf
curl -L -O https://huggingface.co/unsloth/Qwen3.8-27B-GGUF/resolve/main/mmproj-F16.gguf
sha256sum *.gguf
```

Before you download 25 GB, spend 30 seconds on a smoke test with a small model:

```bash
llama-bench -m Qwen3.5-0.8B-Q8_0.gguf -ngl 99 -fa 1 -r 1 -p 512 -t 128
```

If the HIP path is broken, you find out for 800 MB instead of 25 GB.

---

## Step 6 — The systemd service

Create `/etc/systemd/system/llama-server.service`:

```ini
[Unit]
Description=llama.cpp server - Qwen3.8-27B UD-Q6_K_XL + vision on 2x AMD MI50 16GB (gfx906)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=charris
Group=charris

# MI50 reports gfx906 natively, so HSA_OVERRIDE_GFX_VERSION is not needed.
# HSA_ENABLE_SDMA=0 works around the gfx906 SDMA copy bug.
Environment=HSA_ENABLE_SDMA=0
Environment=HIP_VISIBLE_DEVICES=0,1
Environment=ROCBLAS_TENSILE_LIBPATH=/opt/rocm/lib/rocblas/library

WorkingDirectory=/home/charris/models
ExecStart=/usr/local/bin/llama-server \
    --host 0.0.0.0 \
    --port 8080 \
    --model /home/charris/models/Qwen3.8-27B-UD-Q6_K_XL.gguf \
    --mmproj /home/charris/models/mmproj-F16.gguf \
    --image-min-tokens 1024 \
    --image-max-tokens 1536 \
    --split-mode layer \
    --n-gpu-layers 99 \
    --ctx-size 131072 \
    --parallel 1 \
    --flash-attn on \
    --jinja \
    --cache-type-k q4_0 \
    --cache-type-v q4_0 \
    --cache-ram 16384 \
    --spec-type draft-mtp \
    --spec-draft-n-max 3 \
    --batch-size 2048 \
    --ubatch-size 512 \
    --threads 4 \
    --threads-batch 8 \
    --fit-target 512 \
    --tensor-split 53,47

Restart=always
RestartSec=5
TimeoutStartSec=600
LimitMEMLOCK=infinity

[Install]
WantedBy=multi-user.target
```

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now llama-server
systemctl status llama-server
journalctl -u llama-server -f
```

Open the port:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
curl http://127.0.0.1:8080/health
```

Four traps in that unit:

1. **systemd does not expand `~`.** `-m ~/models/model.gguf` fails at exec. Use absolute paths.
2. **`WorkingDirectory` must exist.** Point it at a real directory, or the job fails before the binary runs.
3. **`--ngl` is not a long option.** Use `-ngl` or `--n-gpu-layers`. `--ngl` prints `error: invalid argument:`.
4. **Size the context to the VRAM, not to the model card.** KV costs about 61 KB per token at q8_0. `--spec-type draft-mtp` adds a second KV cache of the same size. 131072 tokens at q8_0 with MTP does not fit. q4_0 KV fits. Then `--tensor-split 53,47` moves about 0.9 GB off the busier card.

---

## Step 7 — Check what you got

```bash
llama-bench -m ~/models/Qwen3.8-27B-UD-Q6_K_XL.gguf -ngl 99 -fa 1 -r 1 -p 512 -t 128
/opt/rocm/bin/rocm-smi --showmeminfo vram
```

Numbers from rumble:

| Measure | Value |
|---|---|
| prefill, pp512 | 250 tok/s |
| prefill, 6582-token prompt | 343 tok/s |
| prefill, 13575-token prompt | 328 tok/s |
| decode, 400 tokens, thinking off | 28.0 tok/s |
| decode, 400 tokens, thinking on with MTP | 33.8 tok/s |
| decode at 128K with q4_0 KV and MTP | 30.1-32.4 tok/s |
| prefill, 31,063-token prompt | 287 tok/s |
| VRAM at 128K context | GPU0 15.9 GB, GPU1 16.5 GB of 17.2 GB each |
| model load | about 25 s |

Two results surprised me.

**Two cards buy capacity, not speed.** Layer split adds per-token synchronisation. Decode efficiency falls from 62 percent of HBM peak on one card to 55 percent across two. One MI50 with a Q4_K_S model nearly matches this pair on a Q6_K model. The second card buys quant level and context length. It does not buy tokens per second.

**The model's own MTP head is the biggest single win.** Speculation lifts decode from 28.0 to 33.8 tok/s here. Longer runs reach 34.7 tok/s. Draft acceptance sits near 0.67. Speculation needs a second KV cache the same size as the first, so it pays only when you have headroom. At 128K that headroom comes from q4_0 KV, and the price is about 3 tok/s.

---

## Gotchas, in the order I hit them

| Symptom | Cause | Fix |
|---|---|---|
| `hipErrorInvalidDeviceFunction` at load | rocBLAS has no gfx906 Tensile kernels | install the gfx906 nightly tarball, check the kernel directory |
| CMake builds a CPU-only binary | `/opt/rocm/bin` not on PATH | export PATH, then re-run configure |
| `dnf` cannot find a build dependency | CRB is off by default | `sudo dnf install -y epel-release` then `sudo crb enable` |
| `No match for argument: ninja`, and `cmake` is missing afterwards | the RPM is `ninja-build`, and one bad name cancels the whole `dnf` transaction | install `ninja-build` |
| Works in a shell, fails in systemd | loader cannot find the ROCm libraries | add `/etc/ld.so.conf.d/llama.cpp.conf`, run `ldconfig` |
| Wrong card size reported | `lspci` prints a generic PCI ID string | read `rocm-smi --showmeminfo vram` |
| `error: invalid argument:` at start | `--ngl` as a long option, or a literal `\n` from `sed -i` | rewrite the unit file from a heredoc |
| Vision loses grounding on small images | Qwen-VL needs at least 1024 image tokens | `--image-min-tokens 1024` |
| `content` comes back empty | the model spent the whole budget on reasoning | ask for 600-900+ tokens, or disable thinking |
| `llama-completion` hangs at warmup | gfx906 SOLVE_TRI hang on hybrid SSM models | use `llama-server`, or add `--no-warmup` |
| `llama-bench -r 3` gives wild numbers | the card throttles between back-to-back reps | run separate `-r 1` calls with a pause |
| `failed to create MTP context` at start | the MTP draft cache doubles the KV cost of the context | use q4_0 KV at 128K, or turn MTP off |

---

## Summary

The MI50 is a deprecated card, and modern ROCm treats it that way. The nightly TheRock tarball restores the one thing that matters: gfx906 kernels in rocBLAS. After that, llama.cpp builds with two flags. The loader needs one config file. The service needs absolute paths and an honest context size.

Two 16 GB MI50 cards run a 27B model at Q6 with vision and a 128K context, at about 31 tokens per second. I bought both cards on AliExpress as used parts. For that money, the box beats anything else I could build at that price.

Prices at the time of writing: a used MI50 16GB on AliExpress costs about AUD 210 to 320 each (USD 141 to 211). eBay AU listings run from about AUD 270 to 550.
