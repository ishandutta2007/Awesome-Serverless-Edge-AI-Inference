# Awesome-Serverless-Edge-AI-Inference

# Top Serverless Edge AI Inference Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Edge-Deployed Models, Serverless GPU Inference & Self-Hosted Runtimes*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Edge AI Inference**. These tools let developers run machine learning models without provisioning GPUs—spanning edge-native inference on global networks (Cloudflare Workers AI), serverless GPU platforms with per-token billing (Together AI, Fireworks, Groq), and self-hosted runtimes that bring OpenAI-compatible APIs to your own hardware.

**Examples** include Cloudflare Workers AI, Together AI, Fireworks AI, Groq, Replicate, Modal, Baseten, Hugging Face Inference, OpenAI API, Anthropic API, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a growing but fragmented open-source foundation. **InferAll** provides a self-hosted, OpenAI-compatible server supporting 17 model types with multi-user serving and optional vLLM acceleration . **ncnn** is Tencent's high-performance inference framework optimized for mobile and edge devices with no third-party runtime dependencies . **vLLM** (not listed in results but foundational) powers many self-hosted serving stacks. The gap versus SaaS is infrastructure: no open-source project replicates Cloudflare's global GPU network, Groq's LPU speed, or Together's managed serverless fleet.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/)**  
  Serverless GPU inference on Cloudflare's global network, running 50+ open-source models. Billed in **Neurons** ($0.011 per 1,000 Neurons) with a free allocation of 10,000 Neurons/day. Supports LLMs, embeddings, image generation (Flux), audio (Deepgram), and more via Workers bindings or REST API .

- **[Together AI](https://docs.together.ai/docs/serverless/overview)**  
  Serverless inference for 100+ open-source models with per-token pricing and no provisioning latency. Supports chat, image, video, and audio models. Cached input discounts available on select models; US-only inference costs 1.25× standard rates . Provisioned Throughput offers guaranteed capacity at $0.05/PTU/minute for production workloads .

- **[Fireworks AI](https://docs.fireworks.ai/serverless/overview)**  
  Multi-tenant serverless inference with six service tiers: Standard, Priority, Fast, Ultra-fast, Flex (50% of Standard), and Spot (50% of Standard, best-effort). Prompt caching is on by default with discounted cached token billing. Models may be deprecated with 2 weeks notice; on-demand deployments recommended for production stability .

- **[Groq](https://console.groq.com/)**  
  LPU-based inference platform optimized for extreme speed. Llama-3.3-70B-SpecDec runs at **1,600 tokens/second** with speculative decoding. Pricing at $0.59/M input and $0.99/M output for 70B-class models . Qwen 3.8 27B available at $0.80/M input and $4.00/M output with multimodal support .

- **[Replicate](https://replicate.com/)**  
  Cloud platform for running open-source ML models with per-second GPU billing. Public models billed by hardware time (T4 at $0.81/hr, A100 80GB at $5.04/hr, H100 at $5.49/hr); some models billed per input/output. Private models run on dedicated hardware and bill for idle time unless using fast-booting fine-tunes .

- **[Modal](https://modal.com/)**  
  Serverless compute for AI/ML with per-second GPU billing. H100 SXM5 at $0.001097/sec (~$3.95/hr), A100 80GB at $0.000694/sec (~$2.50/hr), T4 at $0.000164/sec (~$0.59/hr). Starter plan includes $30/month free compute; containers stay alive 60 seconds after last input by default (configurable) .

- **[Baseten](https://www.baseten.co/)**  
  Model inference platform with a focus on voice agents and real-time AI. Baseten Realtime Voice offers cascaded speech-to-speech at **~$0.01 per audio minute**, with per-component autoscaling for STT, LLM, and TTS. Supports OpenAI Realtime protocol compatibility .

- **[Hugging Face Inference Endpoints](https://huggingface.co/)**  
  Dedicated autoscaling endpoints on managed infrastructure. CPU from ~$0.033/core/hr; GPU entry from ~$0.50/hr, A10G at $1.00/hr, H100 at $10.00/hr. **Scale-to-zero** parks endpoints at $0 when idle; bursty 100–1,000 req/day workloads typically land at $20–60/month .

- **[OpenAI API](https://openai.com/)**  
  Proprietary frontier models (GPT series) with per-token pricing. Not open-source and not edge-deployed, but included as the baseline comparison point for cost and capability in AI inference decisions.

- **[Anthropic API](https://www.anthropic.com/)**  
  Proprietary Claude models with per-token pricing. Like OpenAI, not open-source or edge-native, but a reference point for capability and pricing in the inference market.

## Open-Source GitHub Projects

- **[InferAll](https://pypi.org/project/inferall/)**  
  Self-hosted inference server exposing an **OpenAI-compatible REST API** for 17 model types (chat, embeddings, vision, speech, images, video, and more). Multi-user ready with per-API-key rate limiting and priority levels. Pulls from HuggingFace, Ollama, or Ollama cloud. GPU-optimized with multi-GPU scheduling and optional vLLM acceleration (~50% faster single-stream inference, continuous batching under load). Runs on Python 3.10+ with NVIDIA CUDA; CPU fallback available .

- **[ncnn (Tencent)](https://github.com/Tencent/ncnn)**  
  High-performance neural network inference framework optimized for **mobile, embedded, and edge deployment**. No third-party runtime dependencies; runs across CPU and Vulkan GPU backends. Includes `pnnx` for converting PyTorch/ONNX models to ncnn format. Deploys to Android, iOS, Raspberry Pi, NVIDIA Jetson, WebAssembly, and other edge targets . The strongest open-source option for **true edge inference** (on-device, not server-based).

### Additional Strong Open-Source Options

- **vLLM** — High-throughput LLM serving engine with PagedAttention, continuous batching, and OpenAI-compatible API. The foundation for many self-hosted inference stacks; InferAll uses it as an optional acceleration backend .
- **Ollama** — Simplified local LLM runner with a curated model library and OpenAI-compatible API. Lower throughput than vLLM but much simpler to operate; InferAll can pull models from Ollama registries .
- **llama.cpp** — C/C++ inference for LLMs with GGUF quantization; runs on CPU and GPU, optimized for local and edge deployment. The engine behind many desktop and mobile LLM apps.

**Frameworks for building custom systems**: For a **self-hosted OpenAI-compatible server** with broad model type support, **InferAll** provides the most complete turnkey option . For **true edge/on-device inference**, **ncnn** is the mature choice for mobile and embedded targets . For **high-throughput LLM serving** on your own GPUs, **vLLM** is the standard backend. For **local development and small-scale deployment**, **Ollama** offers the lowest operational barrier. None of these replicate the global distribution of Cloudflare Workers AI, the LPU speed of Groq, or the managed fleet economics of Together/Fireworks.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Edge AI inference" spans different architectures**: Cloudflare Workers AI runs on GPUs at edge locations globally . Groq uses custom LPUs in centralized data centers . Modal, Together, and Fireworks run serverless GPUs in cloud regions. ncnn runs **on the device itself** (phone, embedded board) . These are not interchangeable—evaluate whether you need geographic edge distribution, on-device execution, or managed cloud GPUs.
- **Pricing models vary significantly**: Cloudflare bills per Neuron , Together and Fireworks bill per token with tiered service levels , Groq bills per token , Replicate bills per GPU-second , Modal bills per GPU-second with per-second granularity , and Hugging Face bills per minute with scale-to-zero . The cheapest option depends on your workload's burstiness, model size, and latency requirements.
- **Open-source self-hosting has real costs**: GPU hardware, electricity, and operational overhead are not free. InferAll and vLLM require NVIDIA GPUs for optimal performance ; ncnn targets edge devices but still requires deployment and maintenance effort .
- **Model availability changes**: Fireworks explicitly deprecates serverless models with 2 weeks notice and recommends on-demand deployments for production stability . SaaS platforms may retire models or change pricing; self-hosted stacks give you version control but require you to manage updates.

---

**Made for AI engineers, platform teams, and developers evaluating inference deployment options across edge, serverless, and self-hosted architectures.**  
Let's make AI inference more open, cost-predictable, and honestly scoped.
