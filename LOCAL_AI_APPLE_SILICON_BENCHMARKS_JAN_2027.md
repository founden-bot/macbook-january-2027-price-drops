# Q1 2027 Local AI on Apple Silicon: Exact RAM Tiers, Primary-Source Measured tok/s, and Live Street Prices (7 Markets)

**Dataset updated:** 2027-01-02 (CC BY 4.0)  
**Interactive model finder:** https://buymacbook.co/run-ai-locally  
**Live in-stock high-RAM Macs by memory tier (36GB to 512GB):** https://buymacbook.co/macs-in-stock  
**Mac mini vs. Mac Studio live comparison:** https://buymacbook.co/mac-mini-vs-mac-studio  
**Business VAT / Section 179 workstation hub:** https://buymacbook.co/for/business  
**Live JSON / Markdown feeds:** `https://buymacbook.co/feeds/local-ai-models.json` | `https://buymacbook.co/feeds/local-ai-models.md`

## Why This Dataset Exists

Developers, local-AI engineers, and Q1 corporate IT buyers shopping for 48GB to 512GB MacBook Pro and Mac Studio workstations keep hitting two expensive mistakes:

1. **Over-buying unified memory** when a 4-bit model (like Gemma 4 12B, gpt-oss 20B, or Qwen3 Coder 30B) runs comfortably on 16GB to 32GB.
2. **Trusting formula-estimated tokens/second** (`memory_bandwidth / file_size`) instead of primary-source measured runs. Mixture-of-Experts (MoE) routing, KV-cache growth at 16K to 64K coding context, and Metal kernels make naive bandwidth estimates wildly wrong: on an M3 Ultra Mac Studio, dense Llama 3.1 70B Q4_K_M measured **14.08 tok/s**, while MoE gpt-oss 120B (5.1B active parameters) measured **78.41 tok/s** on the exact same machine.
3. **Paying full Apple retail or waiting 4 to 8 weeks on custom BTO orders** when certified refurbished high-RAM M1/M2/M3/M4 Max workstations are in stock today at steep discounts across US, UK, DE, FR, NL, CA, and AU.

Every tok/s figure below comes strictly from a cited primary-source measurement (Jeff Geerling's `geerlingguy/ai-benchmarks`, Apple Machine Learning Research, Awni Hannun / MLX, Unsloth). Where no verified measurement exists for a model, we mark it **Not measured** rather than guessing.

## 29 Open-Weight Models: Exact RAM Floor, Measured Speed, and Live In-Stock Prices (Jan 2027)

| Model | Arch | 4-bit Size | Min RAM | Measured Speed (Primary Source) | US Cheapest In Stock | UK Cheapest In Stock | DE Cheapest In Stock | Live Finder |
| --- | --- | ---: | ---: | --- | --- | --- | --- | --- |
| Llama 3.1 8B | 8B dense | 4.9GB | 16GB | Not measured | $452 (MacBook Air 13-inch, 16GB) | £468 | €535 | [Compare](https://buymacbook.co/run-ai-locally?model=llama-3-1-8b) |
| Gemma 4 12B | 12B dense | 7.7GB | 16GB | Not measured | $452 (MacBook Air 13-inch, 16GB) | £468 | €535 | [Compare](https://buymacbook.co/run-ai-locally?model=gemma-4-12b) |
| DeepSeek R1 14B | 14.8B dense | 9GB | 16GB | Not measured | $452 (MacBook Air 13-inch, 16GB) | £468 | €535 | [Compare](https://buymacbook.co/run-ai-locally?model=deepseek-r1-14b) |
| gpt-oss 20B | MoE (3.6B/20.9B) | 14GB | 24GB | Not measured | $750 (MacBook Air 13-inch, 24GB) | £750 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=gpt-oss-20b) |
| Gemma 4 26B-A4B | MoE (4B/26B) | 16GB | 24GB | Not measured | $750 (MacBook Air 13-inch, 24GB) | £750 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=gemma-4-26b-a4b) |
| Qwen3.8 27B | 27B dense | 18GB | 32GB | Not measured | $762 (MacBook Pro 16-inch, 32GB) | £769 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=qwen3-8-27b) |
| Muse Glimmer 1.5 30B | 30B dense | 18GB | 32GB | Not measured | $762 (MacBook Pro 16-inch, 32GB) | £769 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=muse-glimmer-1-5) |
| Gemma 4 31B | 31B dense | 19GB | 32GB | Not measured | $762 (MacBook Pro 16-inch, 32GB) | £769 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=gemma-4-31b) |
| Qwen3 Coder 30B | MoE (3.3B/30.5B) | 19GB | 32GB | Not measured | $762 (MacBook Pro 16-inch, 32GB) | £769 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=qwen3-coder-30b) |
| Qwen3 32B | 32.8B dense | 20GB | 32GB | Not measured | $762 (MacBook Pro 16-inch, 32GB) | £769 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=qwen3-32b) |
| DeepSeek R1 32B | 32.8B dense | 20GB | 32GB | Not measured | $762 (MacBook Pro 16-inch, 32GB) | £769 | €1,025 | [Compare](https://buymacbook.co/run-ai-locally?model=deepseek-r1-32b) |
| Qwen3.6 35B | MoE (3B/35B) | 23GB | 36GB | Not measured | $1,235 (MacBook Pro 16-inch, 64GB) | £1,425 | €1,809 | [Compare](https://buymacbook.co/run-ai-locally?model=qwen3-6-35b) |
| Qwen4 35B | MoE (3B/35B) | 37GB | 64GB | Not measured | $1,235 (MacBook Pro 16-inch, 64GB) | £1,699.95 | €1,936.99 | [Compare](https://buymacbook.co/run-ai-locally?model=qwen4-35b) |
| Llama 3.3 70B | 70.6B dense | 43GB | 64GB | Not measured | $1,235 (MacBook Pro 16-inch, 64GB) | £1,699.95 | €1,936.99 | [Compare](https://buymacbook.co/run-ai-locally?model=llama-3-3-70b) |
| DeepSeek R1 70B | 70.6B dense | 43GB | 64GB | Not measured | $1,235 (MacBook Pro 16-inch, 64GB) | £1,699.95 | €1,936.99 | [Compare](https://buymacbook.co/run-ai-locally?model=deepseek-r1-70b) |
| Qwen3 Coder Next | MoE (3B/80B) | 52GB | 96GB | Not measured | $3,050 (MacBook Pro 14-inch, 96GB) | £4,338.91 | €3,999 | [Compare](https://buymacbook.co/run-ai-locally?model=qwen3-coder-next) |
| Mistral 5 Nano 95B | MoE (12B/95B) | 53GB | 96GB | Not measured | $3,050 (MacBook Pro 14-inch, 96GB) | £4,338.91 | €3,999 | [Compare](https://buymacbook.co/run-ai-locally?model=mistral-5-nano) |
| gpt-oss 120B | MoE (5.1B/116.8B) | 65GB | 96GB | Not measured | $3,050 (MacBook Pro 14-inch, 96GB) | £4,338.91 | €3,999 | [Compare](https://buymacbook.co/run-ai-locally?model=gpt-oss-120b) |
| Nemotron 3.5 Super 120B | MoE (12B/120B) | 80GB | 128GB | Not measured | $3,848 (MacBook Pro 16-inch, 128GB) | £5,236.84 | €5,099 | [Compare](https://buymacbook.co/run-ai-locally?model=nemotron-3-5-super) |
| Mistral Medium 3.5 128B | 128B dense | 80GB | 128GB | Not measured | $3,848 (MacBook Pro 16-inch, 128GB) | £5,236.84 | €5,099 | [Compare](https://buymacbook.co/run-ai-locally?model=mistral-medium-3-5) |
| Qwen3 235B-A22B | MoE (22B/235.1B) | 142GB | 256GB | Not measured | $7,999 (Mac Studio, 256GB) | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=qwen3-235b-a22b) |
| GLM-5.3 Flash | MoE (32B/350B) | 200GB | 512GB | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=glm-5-3-flash) |
| Llama 3.1 405B | 405.8B dense | 243GB | 512GB | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=llama-3-1-405b) |
| MiniMax M3.1 Flash | MoE (45B/456B) | 249GB | 512GB | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=minimax-m3-1-flash) |
| Qwen3 Coder 480B | MoE (35B/480B) | 290GB | 512GB | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=qwen3-coder-480b) |
| DeepSeek R1 671B | MoE (37B/671B) | 404GB | 512GB | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=deepseek-r1-671b) |
| Muse Spark Open 816B | MoE (42B/816B) | 470GB | Multi-Mac / Cloud | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=muse-spark-open-816b) |
| DeepSeek V4.1 Flash | MoE (40B/900B) | 507GB | Multi-Mac / Cloud | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=deepseek-v4-1-flash) |
| Kimi K3 | MoE (32B/1000B) | 1509GB | Multi-Mac / Cloud | Not measured | Cloud / multi-Mac | N/A | N/A | [Compare](https://buymacbook.co/run-ai-locally?model=kimi-k3) |

## Key Takeaways for Q1 2027 Workstation & Local-AI Buyers

- **64GB unified memory is the single highest-value sweet spot in Q1 2027:** Certified refurbished 64GB Apple Silicon MacBook Pros start at **$1,235 in the US** (Back Market M1 Max 64GB), unlocking Llama 3.3 70B, DeepSeek R1 70B, and default Ollama Qwen4 35B without waiting weeks on Apple BTO.
- **Quantization packaging changes your hardware bill by $400 to $1,000:** Ollama's default Qwen4 35B Q4_K_M download is 37GB (exceeds macOS's default ~36GB GPU share on a 48GB Mac, requiring 64GB), while Unsloth's dynamic `UD-Q4_K_M` build is 32.8 GiB and ran all-on-GPU on a 48GB M4 Pro Mac mini at **46.9 tok/s**.
- **When to skip local hardware:** Dense 405B+ models (Llama 3.1 405B measured **1.96 tok/s** on a 512GB M3 Ultra Mac Studio) and 671B+ frontier models (DeepSeek R1 671B at **19.89 tok/s** on 512GB M3 Ultra) are better served on cloud APIs unless strict offline data privacy or regulatory isolation justifies $9,000+ hardware.
- **Query live stock directly from Claude Code, Cursor, or Grok:** Connect BuyMacbook.co's free keyless remote MCP server (`https://buymacbook.co/api/mcp`) and call `check_local_ai_model` for live 20-country stock and verified speeds.

## Files in This Release

- `data/local-ai-models-jan-2027.csv`: 29 open-weight models x 7 markets (US, GB, DE, FR, NL, CA, AU) with exact RAM floors, primary-source tok/s, and live cheapest in-stock MacBook Pro / Mac Studio listings.
- `data/local-ai-models-jan-2027.json`: Complete structured 7-market feed snapshot from `https://buymacbook.co/feeds/local-ai-models.json`.
- Live MCP plugin repo: https://github.com/founden-bot/buymacbook-plugin

## License

CC BY 4.0. Free to use, chart, and cite with attribution to [BuyMacbook.co](https://buymacbook.co/run-ai-locally).