# FastGPU extension for Gemini CLI

Ask Gemini CLI what a GPU costs to rent right now, which cloud GPU box runs your open-weight LLM, image, or video model cheapest without OOM, and what a fine-tune will cost. The extension connects FastGPU's hosted, read-only MCP server (`https://fastgpu.co/api/mcp`), which reads live prices from GPU marketplaces, neoclouds and hyperscalers through the day. No API key, nothing to run locally.
<!-- workload-budget -->
## Budget a quarter of fine-tuning, serving and batch inference

[Compare live rentals](https://fastgpu-gpu-workload-budget.static.hf.space/#from=gemini) for one dense model. Include startup time, spot interruptions, disk and transfer charges. Reopen the link before renting to see how the total changed.

Install the extension with the command below and restart Gemini CLI. The [workload budget skill](skills/gpu-workload-budget/) also compares month-to-month servers for the endpoint. Try this example.

> /fastgpu:budget Budget an 8B dense model for Q1 2027. Run 13 QLoRA jobs of 50M tokens each, serve it 24 hours a day and process 90 offline batches of 50M input and 10M output tokens each. Compare spot with one interruption per job against on-demand. Keep the total under $500.

The optional local calculator uses Node.js with built-in fetch. It sends numeric sizing inputs and workload settings to the public FastGPU price APIs. Your spending limit and cost adjustments stay local unless you share the plan link. The hosted MCP connection alone supports individual job and inference quotes.
<!-- /workload-budget -->


## Install

```bash
gemini extensions install https://github.com/founden-bot/fastgpu-gemini
```

Restart Gemini CLI, then ask in plain words or use the commands below.

## Commands

| Command | What it does |
| --- | --- |
| `/fastgpu:price H100 SXM` | Cheapest live price per GPU-hour for a GPU, the provider and how many providers rent it |
| `/fastgpu:fit run Wan 2.2 in ComfyUI` | Minimum VRAM, quantization fit, and cheapest modern cloud GPU box that runs it cleanly |
| `/fastgpu:fit serve DeepSeek-R1 70B at 4-bit` | VRAM the job needs and the cheapest GPU configurations that fit it |
| `/fastgpu:finetune Qwen/Qwen3-8B lora 30M tokens` | Memory, hours and total cost of a fine-tune on every GPU that can hold it |

Plain questions work too: "Which GPU runs FLUX.1-dev or HunyuanVideo 1.5 cheapest without OOM?", "Where is an RTX 5090 or B200 cheapest to rent right now?", "How much VRAM does Llama 3.3 70B or Qwen3-32B need at 8-bit?"

## Tools

- `list_gpu_prices`: one row per GPU model with its cheapest live on-demand price, the provider and the number of providers.
- `match_workload`: ranks GPU configurations that can run a described LLM, ComfyUI/Flux image, or Wan/Hunyuan/LTX video job by live price, with zero-OOM VRAM sizing.
- `estimate_finetune_cost`: LoRA, QLoRA or full fine-tune cost on every GPU that can hold the run.

Each answer links to the GPU's live price page on [fastgpu.co](https://fastgpu.co), where every offer is listed with its provider, region and billing terms. Web calculators & model guides: [VRAM calculator](https://fastgpu.co/vram-calculator) · [Best GPU by model](https://fastgpu.co/best-gpu-for) · [ComfyUI](https://fastgpu.co/best-gpu-for/comfyui) · [AI video cost](https://fastgpu.co/ai-video-cost). How prices are read and checked: [fastgpu.co/methodology](https://fastgpu.co/methodology).

Q1 2027 budget tools: [24/7 GPU vs. LLM API break-even calculator](https://fastgpu.co/gpu-inference-cost-calculator?utm_source=github&utm_medium=readme&utm_campaign=fastgpu-gemini) · [Dedicated bare-metal GPU servers](https://fastgpu.co/bare-metal-gpu?utm_source=github&utm_medium=readme&utm_campaign=fastgpu-gemini) · [8-GPU server rental](https://fastgpu.co/8-gpu-server-rental?utm_source=github&utm_medium=readme&utm_campaign=fastgpu-gemini) · [Interactive HF Space](https://huggingface.co/spaces/fastgpu/llm-inference-cost-calculator).

Also available: the same server for [Claude](https://claude.ai/directory/fastgpu) and any MCP client (`https://fastgpu.co/api/mcp`), the [REST API](https://fastgpu.co/docs), and the open CC BY 4.0 [price dataset](https://github.com/founden-bot/fastgpu-cloud-gpu-prices).

Some of the links are from our partners. We might earn a commission if you click one.

## License

MIT

<!-- short-job-bill -->
### Short & repeated GPU job billing (`compare_short_gpu_jobs`)

Compare actual bills across repeated short GPU runs (CI tests, Whisper batches, ComfyUI bursts, OCR) with verified per-start minimum charges and hourly-vs-bill ranking reversals via `compare_short_gpu_jobs` or [fastgpu.co/gpu-cost-calculator](https://fastgpu.co/gpu-cost-calculator?utm_source=gemini&utm_medium=plugin&utm_campaign=short-gpu-jobs).
<!-- /short-job-bill -->

<!-- vram-benchmark-2027 -->
### 2027 Live Cloud GPU `$/GB-VRAM/hr` & H100 / A100 / RTX 4090 Comparison

Compare live cost per GB of VRAM (`$/GB-VRAM/hr`) and memory bandwidth per dollar (`GB/s per $/hr`) across 69 GPU clouds ([live matrix](https://fastgpu.co/gpu-pricing?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027) | [Open in Colab](https://colab.research.google.com/github/founden-bot/fastgpu-cloud-gpu-prices/blob/main/notebooks/2027_vram_price_and_h100_a100_4090_picker.ipynb) | [Zenodo DOI 10.5281/zenodo.25888266](https://zenodo.org/records/25888266)):

- **RTX 4090 (24 GB):** [$0.17/hr Packet.ai](https://fastgpu.co/providers/packet/rtx-4090?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027) ($0.0071/GB-hr) | [$0.31/hr Vast.ai](https://fastgpu.co/providers/vast/rtx-4090?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027) | [$0.34/hr RunPod](https://fastgpu.co/providers/runpod/rtx-4090?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027)
- **RTX PRO 6000 (96 GB):** [$0.76/hr Packet.ai](https://fastgpu.co/providers/packet/rtx-pro-6000?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027) ($0.0079/GB-hr)
- **A100 80GB:** [$0.79/hr Packet.ai](https://fastgpu.co/providers/packet/a100-80gb?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027) | [$0.87/hr Vast.ai](https://fastgpu.co/providers/vast/a100-80gb?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027) | [Vultr $300 free credit (125 hrs)](https://fastgpu.co/providers/vultr/a100-80gb?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027)
- **H100 PCIe & H100 SXM (80 GB):** [H100 PCIe $1.99/hr on RunPod (+ $10 Google bonus)](https://fastgpu.co/providers/runpod/h100-pcie?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027) | [H100 SXM $1.74/hr on Vast.ai](https://fastgpu.co/providers/vast/h100-sxm?utm_source=gemini&utm_medium=plugin&utm_campaign=vram-price-2027)

Some of the links are from our partners. We might earn a commission if you click one.
<!-- /vram-benchmark-2027 -->
