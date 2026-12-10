# Awesome-Serverless-Edge-AI-Inference

![Awesome Serverless Edge AI Inference Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
<img src="https://img.shields.io/badge/Last%20Updated-Dec%202026-blue?style=flat-square" alt="Last Updated" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

## 📊 Sector Overview & Market Dynamics

The **Serverless Edge AI Inference** market is estimated at **$8.2B (2024)** growing to **$42B+ by 2030** (CAGR ~31%). The sector is **moderately fragmented** — no single winner-take-all; Cloudflare leads edge distribution, Groq dominates speed, Together/Fireworks compete on managed serverless fleets, while open-source (vLLM, Ollama, llama.cpp) captures self-hosted demand. Multi-cloud and hybrid deployments prevent consolidation.

---

## 🏢 SaaS/Hosted Platforms

| Platform | Category | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation/Revenue) | Notes |
|----------|----------|------------------------|------------------|----------------------------------|-------|
| [OpenAI API](https://openai.com/) | Proprietary LLM API | $2.50/M input • $10/M output (GPT-4o) | $5 free credit (expires 30 days) | **$157B valuation** (Oct 2024) • ~$3.4B ARR | Baseline for capability/pricing; not edge-native |
| [Anthropic API](https://www.anthropic.com/) | Proprietary LLM API | $3/M input • $15/M output (Claude 3.5 Sonnet) | $5 free credit (expires 30 days) | **$18.4B valuation** (2024) • ~$1B ARR | Reference for reasoning/coding; not edge-native |
| [Hugging Face Inference Endpoints](https://huggingface.co/) | Managed GPU Endpoints | $0.50/hr (GPU entry) • $1/hr (A10G) • $10/hr (H100) | Scale-to-zero: $0 when idle; no free GPU hours | **$4.5B valuation** (2023) • ~$70M ARR | Scale-to-zero; dedicated autoscaling endpoints |
| [Together AI](https://docs.together.ai/docs/serverless/overview) | Serverless GPU Inference | $0.10/M input • $0.30/M output (Llama-3.1-8B) | $25 free credits (~250M tokens) | **$1.25B valuation** (2024) • ~$50M ARR | 100+ models; per-token; cached input discounts |
| [Fireworks AI](https://docs.fireworks.ai/serverless/overview) | Serverless GPU Inference | $0.20/M input • $0.60/M output (Llama-3.1-8B) | $10 free credits (~50M tokens) | **$550M valuation** (2024) • ~$20M ARR | 6 service tiers; prompt caching by default |
| [Modal](https://modal.com/) | Serverless GPU Compute | $0.59/hr (T4) • $2.50/hr (A100 80GB) • $3.95/hr (H100) | $30/month free compute credits | **$350M valuation** (2024) • ~$15M ARR | Per-second billing; containers stay alive 60s |
| [Baseten](https://www.baseten.co/) | Real-time Voice/Inference | $0.01/audio min (Realtime Voice) • $0.0006/sec (GPU) | $30 free credits/month | **$200M valuation** (2024) • ~$10M ARR | Voice agents focus; OpenAI Realtime compatible |
| [Replicate](https://replicate.com/) | Per-Second GPU Billing | $0.81/hr (T4) • $5.04/hr (A100 80GB) • $5.49/hr (H100) | No free tier; pay-per-use only | **$150M valuation** (2023) • ~$8M ARR | Public models billed by hardware time |
| [Groq](https://console.groq.com/) | LPU Inference | $0.59/M input • $0.99/M output (Llama-3.3-70B) | **1M tokens/day free** (Llama-3.3-70B) | **$1B valuation** (2024) • ~$5M ARR | 1,600 tok/s; LPU hardware; speculative decoding |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | Edge GPU Inference | $0.011 per 1,000 Neurons | **10,000 Neurons/day free** (~500K tokens) | **$30B market cap** (public) • ~$1.3B ARR | 50+ models on global edge network; Workers bindings |

> **Sorting:** By company valuation (descending). Public companies use market cap; private use last funding valuation. ARR estimates from public reports/press.

---

## 🔧 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description | Best For |
|---------|---------|-------------|----------|
| [ollama/ollama](https://github.com/ollama/ollama) | [![Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers) **189,842** | Local LLM runner with curated model library & OpenAI-compatible API | Local dev, small-scale deployment, lowest ops barrier |
| [ggerganov/llama.cpp](https://github.com/ggerganov/llama.cpp) | [![Stars](https://img.shields.io/github/stars/ggerganov/llama.cpp?style=social&color=white)](https://github.com/ggerganov/llama.cpp/stargazers) **138,593** | C/C++ LLM inference with GGUF quantization; CPU/GPU optimized | Local/edge deployment; desktop & mobile LLM apps |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | [![Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers) **98,607** | High-throughput LLM serving with PagedAttention & continuous batching | High-throughput self-hosted serving; production stacks |
| [lm-sys/FastChat](https://github.com/lm-sys/FastChat) | [![Stars](https://img.shields.io/github/stars/lm-sys/FastChat?style=social&color=white)](https://github.com/lm-sys/FastChat/stargazers) **39,554** | Platform for training/serving/evaluating chat LLMs | Chat LLM development, evaluation, multi-model serving |
| [ml-explore/mlx](https://github.com/ml-explore/mlx) | [![Stars](https://img.shields.io/github/stars/ml-explore/mlx?style=social&color=white)](https://github.com/ml-explore/mlx/stargazers) **29,450** | Array framework for Apple Silicon; unified memory LLM inference | Apple Silicon optimization; local inference on Mac |
| [Tencent/ncnn](https://github.com/Tencent/ncnn) | [![Stars](https://img.shields.io/github/stars/Tencent/ncnn?style=social&color=white)](https://github.com/Tencent/ncnn/stargazers) **24,177** | High-performance inference for mobile/embedded/edge; no deps | **True edge/on-device** (Android, iOS, Pi, Jetson, WASM) |
| [tensorflow/tfjs](https://github.com/tensorflow/tfjs) | [![Stars](https://img.shields.io/github/stars/tensorflow/tfjs?style=social&color=white)](https://github.com/tensorflow/tfjs/stargazers) **19,163** | ML in JavaScript; browser & Node.js; WebGL/WASM backends | Browser-based inference; client-side ML |
| [apache/tvm](https://github.com/apache/tvm) | [![Stars](https://img.shields.io/github/stars/apache/tvm?style=social&color=white)](https://github.com/apache/tvm/stargazers) **13,947** | End-to-end ML compiler stack; hardware acceleration | Model optimization & deployment across hardware |
| [huggingface/text-generation-inference](https://github.com/huggingface/text-generation-inference) | [![Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers) **10,870** | Production-ready LLM inference server with OpenAI API | High-performance self-hosted LLM serving |

> **Sorting:** By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page. Stars_Counts as of Dec 2026.

### Additional Strong Open-Source Options

- **InferAll** — Self-hosted OpenAI-compatible server for 17 model types; multi-user; optional vLLM acceleration (~50% faster). PyPI: `inferall`
- **ONNX Runtime** (`microsoft/onnxruntime`) — Cross-platform ML inferencing accelerator; hardware-optimized execution providers
- **BentoML** — Framework for building ML-powered APIs; model serving with auto-scaling
- **SGLang** (`sgl-project/sglang`) — Fast serving for LLMs with RadixAttention; structured output support

---

## 🎯 Framework Selection Guide

| Need | Recommended |
|------|-------------|
| **Self-hosted OpenAI-compatible server** (broad model types) | **InferAll** — most complete turnkey option |
| **True edge/on-device inference** (mobile, embedded) | **ncnn** — mature, no runtime deps, Vulkan/CPU backends |
| **High-throughput LLM serving** (own GPUs, production) | **vLLM** — standard backend; PagedAttention, continuous batching |
| **Local dev / small-scale deployment** | **Ollama** — lowest operational barrier; curated model library |
| **Apple Silicon optimization** | **MLX** — unified memory; native Metal performance |
| **Browser / client-side inference** | **TensorFlow.js** / **ONNX Runtime Web** — WASM/WebGL |
| **Model optimization & compilation** | **Apache TVM** — end-to-end compiler stack |

> **Reality check:** None of these replicate Cloudflare's global GPU network, Groq's LPU speed, or Together/Fireworks' managed fleet economics. Self-hosting = GPU hardware + electricity + ops overhead.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing format)
3. **Include:** name, link, 1–2 sentence description, SaaS vs open-source, pricing (if SaaS), GitHub_Stars (if OSS)
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## 📜 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Edge AI inference" spans different architectures:** Cloudflare Workers AI runs on GPUs at edge locations globally. Groq uses custom LPUs in centralized data centers. Modal, Together, and Fireworks run serverless GPUs in cloud regions. ncnn runs **on the device itself** (phone, embedded board). These are not interchangeable — evaluate whether you need geographic edge distribution, on-device execution, or managed cloud GPUs.
- **Pricing models vary significantly:** Cloudflare bills per Neuron, Together and Fireworks bill per token with tiered service levels, Groq bills per token, Replicate bills per GPU-second, Modal bills per GPU-second with per-second granularity, and Hugging Face bills per minute with scale-to-zero. The cheapest option depends on your workload's burstiness, model size, and latency requirements.
- **Open-source self-hosting has real costs:** GPU hardware, electricity, and operational overhead are not free. InferAll and vLLM require NVIDIA GPUs for optimal performance; ncnn targets edge devices but still requires deployment and maintenance effort.
- **Model availability changes:** Fireworks explicitly deprecates serverless models with 2 weeks notice and recommends on-demand deployments for production stability. SaaS platforms may retire models or change pricing; self-hosted stacks give you version control but require you to manage updates.

---

## 💖 Support

If this curated list helps you navigate the Serverless Edge AI Inference landscape, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and growing. Thank you! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Edge-AI-Inference&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Edge-AI-Inference&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Edge-AI-Inference&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Edge-AI-Inference&type=date&legend=top-left)

---

<div align="center">

**Made for AI engineers, platform teams, and developers evaluating inference deployment options across edge, serverless, and self-hosted architectures.**  

Let's make AI inference more open, cost-predictable, and honestly scoped. 🚀

</div>
