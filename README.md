# dev-10x-ai-live

Hands-on code for the **dev-10x AI live classes**. Each folder is a
self-contained mini-project you can clone, run, and tear down.

## Modules

- [`multi-model-stack/`](./multi-model-stack) — One GPU server, one
  OpenAI-compatible endpoint, three models behind it: a chat LLM
  (vLLM), an embedding model (vLLM), and Whisper transcription
  (speaches). All wired through LiteLLM.

---

## Requirements (any GPU module)

- **NVIDIA GPU** with recent drivers — **80 GB+ VRAM** for the defaults
  (Qwen4-35B-A3B, e.g. H100, H200, RTX PRO 6000, B200). 24-48 GB cards
  work with the Qwen3-8B fallback preset.
- **32 GB+ system RAM**: Qwen4 offloads its ~20 GB N-gram table to host
  memory.
- **Linux** (Ubuntu 22.04 / 24.04 recommended) with **Docker Engine**
  and the **NVIDIA Container Toolkit**.
- Outbound internet (models are pulled from Hugging Face on first run).

### Install Docker + NVIDIA Container Toolkit (Ubuntu)

If you don't have them yet, copy-paste this block on the server:

```bash
# Docker
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker

# NVIDIA Container Toolkit
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -fsSL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

# Wire NVIDIA into Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### Sanity check

```bash
sudo docker run --rm --runtime=nvidia --gpus all \
  nvidia/cuda:12.6.3-base-ubuntu24.04 nvidia-smi
```

You should see your GPU. If not, fix the toolkit before continuing.

---

## Quickstart — `multi-model-stack`

### 1. Get the code on the server

```bash
git clone https://github.com/barckcode/dev-10x-ai-live.git
cd dev-10x-ai-live/multi-model-stack
```

### 2. Tune the `.env` to match your GPU

```bash
cp .env.example .env
# edit .env if needed (see comments inside)
```

The defaults run **Qwen4-35B-A3B (FP8) + Qwen3-Embedding-8B + Whisper
large-v3** on a single 80 GB+ GPU. The LLM is always exposed as `qwen4`.
Common edits:

| GPU class | What to change in `.env` |
|---|---|
| 80 GB+ (H100, H200) | Keep defaults. |
| 96 GB+ Blackwell (RTX PRO 6000, B200) | Optional: `LLM_KV_DTYPE=nvfp4` and a bigger `LLM_MAX_LEN` (e.g. `131072`). Set `TORCH_CUDA_ARCH_LIST=12.0+PTX` if kernels fail to load. |
| 24–48 GB (3090/4090, A6000, L40S) | Qwen4 does not fit. Use the Qwen3-8B fallback block in `.env.example` (`LLM_MODEL=Qwen/Qwen3-8B`, `LLM_TOOL_PARSER=hermes`, `LLM_REASONING_PARSER=qwen3`, ...). |
| <16 GB | Fallback block plus `LLM_MODEL=Qwen/Qwen3-4B`, `EMBED_MODEL=Qwen/Qwen3-Embedding-0.6B`, `WHISPER_MODEL=Systran/faster-whisper-small`. |

Qwen4 needs the `vllm/vllm-openai:qwen4` image (the default `VLLM_IMAGE`)
or a vLLM nightly; older vLLM releases do not know the architecture.

### 3. Bring the stack up

```bash
sudo docker compose up -d
```

First boot downloads ~80 GB of weights, so it takes **5–10 min**. Watch
progress with:

```bash
sudo docker compose logs -f vllm-llm
```

Wait until you see `Application startup complete` for the LLM and
`docker compose ps` shows all four services as `(healthy)`.

### 4. Smoke-test everything

```bash
./test.sh
```

Expected output:

```
── list /v1/models                                  ✓ PASS
── chat /v1/chat/completions (qwen4)                ✓ PASS
── embeddings /v1/embeddings (qwen3-embedding)      ✓ PASS
── transcription /v1/audio/transcriptions (whisper) ✓ PASS

 pass=4  fail=0
```

(The script needs `ffmpeg` for the audio test: `sudo apt-get install -y ffmpeg`.)

### 5. Call the API yourself

The endpoint is `http://<server-ip>:4000/v1` and behaves like the
OpenAI API. The master key is whatever you set in `LITELLM_MASTER_KEY`
(default `sk-class-demo`).

```bash
# chat
curl http://<server-ip>:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-class-demo" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen4","messages":[{"role":"user","content":"hi"}],"reasoning_effort":"low"}'

# embeddings
curl http://<server-ip>:4000/v1/embeddings \
  -H "Authorization: Bearer sk-class-demo" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3-embedding","input":"hello"}'

# transcription
curl http://<server-ip>:4000/v1/audio/transcriptions \
  -H "Authorization: Bearer sk-class-demo" \
  -F "model=whisper" -F "file=@your-audio.wav"
```

Python (OpenAI SDK):

```python
from openai import OpenAI
client = OpenAI(base_url="http://<server-ip>:4000/v1", api_key="sk-class-demo")
print(client.chat.completions.create(
    model="qwen4",
    messages=[{"role": "user", "content": "Hello"}],
    reasoning_effort="low",  # xhigh / high (default) / low / none
).choices[0].message.content)
```

Qwen4 thinks by default (`reasoning_effort="high"`). The thinking comes
back in `message.reasoning_content`, separate from the answer. Use
`low` for quick answers or `none` to disable it. Recommended sampling:
`temperature=1.0, top_p=0.95` with thinking, `temperature=0.7, top_p=0.8`
without.

### 6. Tear it all down

```bash
sudo docker compose down -v       # stops containers, deletes volumes (cached weights!)
```

To keep the cache for a faster next boot, drop the `-v`.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `vllm-llm` stays `(unhealthy)` but `/v1/models` works | The `python` binary is missing in the image. Make sure the healthcheck uses `python3` (it does on `main`). |
| `vllm-llm` OOM at startup | Lower `LLM_MAX_LEN` first. With Qwen4 the weights alone take ~40 GB, so `LLM_GPU_UTIL` below ~0.55 on an 80 GB card leaves no KV cache. |
| `vllm-llm` fails with an unknown architecture (`Qwen4MoeForConditionalGeneration`) | Your vLLM image is too old. Use `VLLM_IMAGE=vllm/vllm-openai:qwen4`. |
| `vllm-llm` killed by the OOM killer (host, not GPU) | Qwen4 keeps a ~20 GB N-gram table in system RAM. The server needs 32 GB+ RAM. |
| Chat returns empty `content` | The model spent `max_tokens` thinking. Raise `max_tokens` or send `reasoning_effort: "low"` / `"none"`. |
| `vllm-embedding` OOM after LLM started | Lower `EMBED_GPU_UTIL`. The LLM grabs memory first; the embedding service sees the remainder. |
| Whisper request returns `Model not installed locally` | The first request triggers a download. Re-run `./test.sh` or `POST /v1/models/Systran/faster-whisper-large-v3` directly to `:8090`. |
| `No connected db` from LiteLLM | The key you sent doesn't match `LITELLM_MASTER_KEY`. Check your `.env`. |

---

Open an issue if anything breaks on your hardware.
