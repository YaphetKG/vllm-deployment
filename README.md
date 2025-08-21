#  Docker Image for VLLM

This repo provides a **Docker setup** and **entrypoint script** for running [vLLM](https://github.com/vllm-project/vllm), a high-throughput inference engine for LLMs.
It supports **OpenAI-compatible APIs**, GPU acceleration, and Kubernetes deployment with Helm.

---

## 🔧 Prerequisites

* Docker 20.10+
* NVIDIA GPU + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
* (Optional) Hugging Face Hub token for gated/private models

---

## 🛠 Build the Image


```bash
docker build --build-arg VLLM_VERSION=gptoss -t my-vllm .
```

---

## 🚀 Run Locally

```bash
docker run --runtime nvidia --gpus all \
  -p 8000:8000 \
  -e MODEL=mistralai/Mistral-7B-Instruct-v0.1 \
  -e NUM_GPU=1 \
  my-vllm
```

Optional env vars (handled by `entrypoint.sh`):

* `MODEL` *(required)* – Hugging Face model name or local path
* `NUM_GPU` – tensor parallelism (default: 1)
* `PORT` – API port (default: 8000)
* `QUANTIZATION`, `DTYPE`, `GPU_MEMORY_UTILIZATION`, `MAX_MODEL_LEN`, `CHAT_TEMPLATE` – advanced tuning

---

## 💬 API Example

Once running, query via OpenAI-compatible API:

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mistralai/Mistral-7B-Instruct-v0.1",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

---

## ☸️ Kubernetes (Helm)

Deploy with [SubstratusAI Helm charts](https://github.com/substratusai/helm):

```bash
helm repo add substratusai https://substratusai.github.io/helm
helm repo update

helm install vllm-release substratusai/vllm \
  --set model=mistralai/Mistral-7B-Instruct-v0.1
```

Forward the service:

```bash
kubectl port-forward svc/vllm-release 8000:8000
```

Uninstall:

```bash
helm uninstall vllm-release
```

---

## 📌 Tips

* Mount HF cache for faster startups:
  `-v ~/.cache/huggingface:/root/.cache/huggingface`
* Pass `HUGGING_FACE_HUB_TOKEN` if needed.
* Use `--ipc=host` for large models to avoid shared memory issues.
* For gemma models Pass the bundled Jinja chat template as an additional arg:
  The Dockerfile copies the template to /workspace/gemma_chat_template.jinja.  
    ```bash 
    docker run --runtime nvidia --gpus all \
      -p 8000:8000 \
      -e MODEL=mistralai/Mistral-7B-Instruct-v0.1 \
      -e CHAT_TEMPLATE=/workspace/gemma_chat_template.jinja \
      my-vllm:0.5.4
    ```
    This ensures vLLM starts with: `--chat-template /workspace/gemma_chat_template.jinja`
---

## 📜 License

 MIT

