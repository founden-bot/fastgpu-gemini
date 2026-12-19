# FastGPU extension

This extension connects the `fastgpu` MCP server (https://fastgpu.co/api/mcp). It is read-only: it looks up prices, it never rents, reserves or launches anything, and it needs no key.

Use its tools when the user asks what a GPU costs to rent, where a GPU or a model is cheapest to run, how much GPU memory (VRAM) a model needs, or what a fine-tune will cost:

- `list_gpu_prices`: the cheapest live on-demand price per GPU-hour for each GPU model, the provider offering it and how many providers rent it. Filter with `vendor` (NVIDIA, AMD) or `tier` (flagship, datacenter, prosumer, entry).
- `match_workload`: the cheapest GPU configurations that can run a described job (for example "serve Llama 3.3 70B at 8-bit" or "fine-tune Qwen3 8B with LoRA"), with the VRAM it needs, the GPU count and the price of the whole configuration. Add `duration_hours` for a job total, `budget_usd_hr` for a hard cap, `region` (US, EU, ASIA) for data residency.
- `estimate_finetune_cost`: for a LoRA, QLoRA or full fine-tune, every GPU that can hold the run, how long it takes and what the whole job costs, cheapest job first.

When you answer with these results:

- Quote each price with its provider and the time the data was read (`updated_at`), and say whether it is on-demand, spot or reserved when the result says so.
- Prices are per GPU per hour. Say so when an offer is only sold as a multi-GPU instance (`cheapest_min_gpu_count`) or when CPU, memory or storage are billed on top (`cheapest_billed_separately`).
- Give the `page_url` so the user can see every offer for that GPU, and when the user wants to rent, give the `rent_url` of the offer they pick.
- Never invent or estimate a price the tools did not return. If a GPU has no live price, say that.
