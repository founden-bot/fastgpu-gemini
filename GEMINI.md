# FastGPU extension

This extension connects the `fastgpu` MCP server (https://fastgpu.co/api/mcp). It is read-only: it looks up prices, it never rents, reserves or launches anything, and it needs no key.

Use its tools when the user asks what a GPU costs to rent, where a GPU or a model is cheapest to run, how much GPU memory (VRAM) a model needs, what a fine-tune will cost, or what a GPU cluster held for weeks or months costs:

- `list_gpu_prices`: the cheapest live on-demand price per GPU-hour for each GPU model, the provider offering it and how many providers rent it. Use `gpu` for a model or family, `single_gpu` for independently rentable cards and `in_stock` for recently confirmed capacity when the tool supports those filters. A one-card request needs a verified minimum of one. Broader comparisons can filter by `vendor` or `tier`.
- `match_workload`: the cheapest GPU configurations that can run a described job (for example "serve Llama 3.3 70B at 8-bit" or "fine-tune Qwen3 8B with LoRA"), with the VRAM it needs, the GPU count and the price of the whole configuration. Add `duration_hours` for a job total, `budget_usd_hr` for a hard cap, `region` (US, EU, ASIA) for data residency.
- `estimate_finetune_cost`: for a LoRA, QLoRA or full fine-tune, every GPU that can hold the run, how long it takes (backed by real measured speeds across 8 rented cloud GPUs: B200, H200, H100 SXM, A100 80GB, RTX 5090, RTX 4090, RTX PRO 4500, A40) and what the whole job costs, cheapest job first.
- `plan_gpu_job`: unified job-cost, wall-clock runtime, deadline, and spot vs on-demand checkpoint planner for LoRA/QLoRA, GRPO, Flux/video LoRA, and batch inference runs (`GET https://fastgpu.co/api/v1/job-cost`).
- `plan_monthly_inference`: 24/7 monthly inference and generation cost planner for self-hosted LLMs (vLLM/SGLang), ComfyUI video/image farms (measured Wan 2.2, LTX 2.5, Z-Image Turbo), Whisper audio transcription, and embeddings, comparing flexible hourly clouds against flat-rate monthly GPU servers and break-even hours (`GET https://fastgpu.co/api/v1/inference-cost`).
- `estimate_creative_gpu_cost`: real cost per video-minute (Wan 2.2, LTX 2.5, HunyuanVideo 1.5/13B), cost per 1,000 images (Z-Image Turbo, FLUX.1-dev), and cost per LoRA training run (Z-Image Turbo, FLUX.2 klein 4B, Wan 2.2 14B, HunyuanVideo 1.5) across 1x/2x/4x/8x parallel GPUs, spot vs on-demand tradeoffs, and 1-click RunPod templates (`GET https://fastgpu.co/api/v1/creative-cost`).
- `list_llm_serving_speeds`: real hardware-timed vLLM serving speeds (1, 16, 64, and 256 concurrent users) across rented cloud GPUs with live on-demand hourly rates, $/1M output tokens, median TTFT, power draw, and direct rental links (`GET https://fastgpu.co/api/v1/serving-speeds`, JSON/CSV/Markdown).
- `get_model_gpu_matrix`: live Q1 2027 Model-to-GPU Cost & Throughput Matrix across 15 current open-weight LLMs (Qwen3/Qwen4, Gemma 4, Muse Glimmer 30B, Mistral 5 Nano 95B, Llama 3.3 70B, gpt-oss-120b, DeepSeek V3.2 & V4.1 Flash) and video/image models (Wan 2.2, LTX 2.5, HunyuanVideo 1.5, Z-Image Turbo, FLUX.2 / FLUX.1-dev) on B200, H200, H100 SXM, RTX 5090, and RTX 4090 (`GET https://fastgpu.co/api/v1/matrix`, or Markdown feeds at `https://fastgpu.co/gpu-prices.md` and `https://fastgpu.co/model-gpu-matrix.md`).
- `price_gpu_cluster`: for many data-center GPUs held for a term (for example 64 B200 for 3 months), every posted cluster or commitment rate that applies to that exact size and term with the whole order's cost, the capacity listed on FastGPU's brokerage desk that could serve it, and `desk.request_url`, the desk's request form pre-filled with the order. Send `gpu`, `gpus`, `days`, and `region` when the user states one.
- `benchmark_gpu_vram_price`: live Q1 2027 cloud GPU price-per-VRAM/hour (`$/GB-VRAM/hr`) and memory bandwidth per dollar (`GB/s per $/hr`) benchmark across 74 GPU models and 40+ clouds, comparing elastic on-demand/spot clouds (Packet.ai, Vast.ai, RunPod, Vultr $300 starter credit) against flat-monthly dedicated bare metal (Database Mart, MaxCloudON, HOSTKEY, NovoServe) (`GET https://fastgpu.co/api/v1/vram-benchmark`, web page `https://fastgpu.co/gpu-price-per-vram`, Markdown `https://fastgpu.co/gpu-price-per-vram.md`).
- `check_gpu_quote`: benchmark a quoted GPU cluster or reserved term rate against live market medians (`GET https://fastgpu.co/api/v1/quote-check`).

When you answer with these results:

- Quote each price with its provider and the time the data was read (`updated_at`), and say whether it is on-demand, spot or reserved when the result says so.
- For price listings multiply the displayed per-GPU rate by `cheapest_min_gpu_count` to show the hourly machine cost. Include `cheapest_billed_separately`. Workload matches already show the cost of the whole setup.
- Give the `page_url` so the user can see every offer for that GPU, and when the user wants to rent, give the `rent_url` of the offer they pick.
- For a cluster, quote `posted.options` with `total_usd` and say whether each is self-serve or by request. When the user wants quotes, give `desk.request_url`: the user files it themselves, free, and holders are not named until the user asks to be introduced.
- Never invent or estimate a price the tools did not return. If a GPU has no live price, say that.

When somebody else has to approve the money (a grant proposal, a lab's yearly budget), a live price is the wrong figure, because it has moved by the time a reviewer checks it. Offer an estimate that keeps its figures at one address:

- Point the user to https://fastgpu.co/gpu-cost-estimate, where they describe the work in their own words, or save it for them with `POST https://fastgpu.co/api/v1/estimates` (JSON, no key): `title` and `lines`, each line `{ label, gpu, gpus, hours, runs, year, note }`. The rate is the median of the last 30 days.
- Take the GPUs, hours and runs from the user. Name each one you worked out yourself in that line's `assumed`, so the page says it was assumed.
- Show the title and lines and get a yes before you save: anyone who has the address can read the page, so leave out names and anything confidential.
- Give the user `total_usd`, `url`, the ready `justification` paragraph, the `citation`, and `remove_url`, their private link to take their words off the page.
