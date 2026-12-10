# LLM Pricing Landscape Survey (Open-Weight + Closed-Source, Dec 2026)

> English · [中文版](README.md)

- Survey date: 2026-12-10 (v2)
- New in v2: (1) closed-source frontier models added, (2) six-axis comparison by billing model, (3) overseas open-weight **hosting price matrix** (fills the gap in v1), (4) source reliability grading (A/B/C)
- Scope: open-weight models + mainstream closed-source commercial APIs; for enterprise procurement and personal/small-team selection
- FX assumption: $1 ≈ ¥7.1; all prices are per million tokens. Promo and time-of-day prices change frequently — re-verify on the latest pricing page before committing.
- Framing: pricing is decomposed into six billing modes — on-demand per-token, cache/batch discounts, subscription/seat, provisioned/committed throughput, free tier, and self-hosting. **Open source ≠ free**: the weights are free; you pay for compute, hosting, and managed services.

---

## 1. Key Takeaways (TL;DR)

1. **Pricing is now highly stratified — the cheapest and priciest tiers differ by >100×.** The budget tier (Qwen3.7-Flash, Gemini 3.5 Flash-Lite, hosted gpt-oss-20b) starts around $0.03–0.10 input; the frontier tier (Claude Opus 5.5, Grok 5) runs $3–5 input and $15–25 output. Picking the wrong tier can change a bill by two orders of magnitude.
2. **The open-weight leaders (DeepSeek / GLM / Qwen) are typically 3–5× cheaper than same-generation closed flagships.** DeepSeek V4.1-Flash is $0.15/$0.60 off-peak, GLM-5.3 $1.40/$4.40, Qwen3.8-Max (China) $2/$6 — versus GPT-6.1 Sol / Claude Sonnet 5.5 at $2/$10 and Claude Opus 5.5 at $5/$25.
3. **Closed-source also has budget tiers that compete head-on with open weights:** GPT-6.1 Mini $0.40/$1.60, Claude Haiku 5.5 $0.40/$2, Gemini 3.5 Flash $0.30/$2.50, Grok 4 Fast $0.20/$0.50 — squarely in open-weight lightweight territory.
4. **Cache hits are the biggest hidden discount:** OpenAI/Anthropic cache reads cost ~10% of input, DeepSeek cache hits drop to $0.003 (~98% off), GLM to $0.26 (~81% off). For coding agents, RAG, and long system prompts, caching can cut bills by more than half.
5. **Batch is commonly 50% off:** offered by OpenAI / Anthropic / Google / Alibaba Cloud. Ideal for offline evaluation, batch generation, and non-realtime jobs — don't miss it.
6. **Overseas open-weight models have no single "official price":** Meta/Mistral/Google mostly sell through third-party hosts (Together / Fireworks / Groq / Bedrock / DeepInfra). The same model can vary 1.5–2.5× in price — **choosing a host often matters more than choosing a model** (see Section 4).
7. **Subscriptions/seats are becoming the default for coding/office agents:** closed-source (ChatGPT Business ~$25–30/seat, Claude Team, Gemini Workspace) and open camp (GLM Coding Plan ¥598–1,198/seat, DeepSeek/Kimi plans) both push "per-seat monthly + credit quota" over pure per-token.
8. **Provisioned/committed throughput is the enterprise cost battleground:** 30–50% cheaper than on-demand at steady high load, but requires 1–3 month commitments and utilization accounting; below ~50% utilization it usually loses to on-demand.
9. **Self-hosting is not a shortcut to savings.** Frontier models (1.6T/2.4T class) need 8× H200/B200 or ~24× 80GB cards, from ~¥33k/month; **below ~$50k/month of API spend, self-hosting rarely pencils out.** The real driver is data residency/compliance.
10. **One-line selection:** general Q&A → cheapest tier (Qwen3.7-Flash / Gemini Flash-Lite); coding agents → cheap tier + high cache hit (DeepSeek V4.1-Flash / GLM Flash / GPT-6.1 Mini); frontier quality → Sonnet 5.5 / GPT-6.1 Sol / GLM-5.3; data-sensitive and high volume → self-host open weights.

---

## 2. License Landscape (Open Weights — determines self-hosting/resale rights)

| Category | Models (current) | Enterprise notes |
|---|---|---|
| Unconditional commercial (MIT / Apache-2.0 / OpenMDW) | DeepSeek V4.1-Flash (MIT), GLM-5.3-Flash (MIT), Qwen3.8-27B (Apache 2.0), gpt-oss-120b/20b (Apache 2.0), Gemma 4 (Apache 2.0 since 2026-04), NVIDIA Nemotron 3.5 (OpenMDW-1.1), Xiaomi MiMo V2.6 | Keep NOTICE; modify/resell OK. Apache includes a patent grant; MIT does not (some legal teams treat this as a gap). |
| Revenue/user threshold | Llama 4 (700M MAU threshold + "Built with Llama" attribution + derivative naming prefix + AUP; multimodal not licensed to EU entities); Meta Muse Glimmer 30B reverted to Apache 2.0 | SMBs are far below 700M MAU; EU companies using Llama 4 multimodal need the end-user exemption. |
| Revenue cap (full commercial) | Mistral Medium 3.5 / Large 4 (Modified MIT, monthly revenue ≤ $20M), LFM (annual revenue ≤ $10M) | Commercial license required above threshold; irrelevant to 99% of firms. |
| MaaS/resale clauses | Kimi K3.1-Pro, Meta Muse Spark Open ($20M revenue over 12 months), GLM-5.3 ($10B), Qwen Community 1.0 (MaaS or AI coding/office assistants: 100M MAU or $20M monthly revenue) | Triggered only when reselling the model as an API (MaaS business); internal product integration usually not covered. |
| Regional restriction | Baidu ERNIE 5.5 Flash Base (excludes EU/UK/South Korea) | Avoid if you have EU business lines. |

Bottom line: **in 2026 the mainstream "open" approach is MIT/Apache with no strings; restrictions target model resale / large MaaS revenue** — vendors fear you'll use free weights to undercut their own API. Internal use, product features, and SaaS integration are generally unrestricted.

---

## 3. Billing-Mode Comparison (Core)

### 3.0 Six Billing Modes at a Glance

| Billing mode | Unit | Typical discount/feature | Best for | Main risk |
|---|---|---|---|---|
| On-demand per-token | $/M tokens (input/output split) | No commitment, pay-as-you-go | Unknown/variable traffic, early projects | Output is often 4–5× input price; long outputs blow budgets |
| Cache / batch | Cache-read price; batch 50% | Cache read as low as 10%; batch 50% | Long system prompts, RAG, offline batch | Requires call changes; batch is delayed (hours) |
| Subscription / seat | ¥/$ per user/month + quota | Per-seat monthly, overage on-demand | Coding/office agent teams | Quota limited to official tool environments; no resale |
| Provisioned / committed | Per unit/hour or committed spend | 30–50% cheaper at steady load | Large-enterprise steady high load | Loses if utilization is low; 1–3 month lock-in |
| Free tier / open weights | $0 credit / free weights | Rate/model/time limits | Prototyping, evaluation | No production SLA |
| Self-host / private | GPU hardware + power + ops | No token fee, low marginal cost | Data residency, very high steady volume | High fixed cost, needs MLOps |

### 3.1 Unified On-Demand Price Table (open official + closed, $/M tokens, 2026-11 snapshot)

> Standard tier, non-promo, non-time-of-day. "Cache" = cache-hit input price. Source grade per Section 9.

| Model | Type | Input | Output | Cache-hit input | Context | Source grade |
|---|---|---:|---:|---:|---|---|
| Qwen3.7-Flash | Open | 0.03 | 0.11 | — | 1M | A (Alibaba) |
| Qwen3.8-Flash | Open | 0.14 | 0.42 | — | 1M | A (Alibaba) |
| DeepSeek V4.1-Flash | Open | 0.15 (peak 0.30) | 0.60 (peak 1.20) | 0.003 | 1M (max output 384K) | A (DeepSeek) |
| GLM-5.3-Flash | Open | 0.15 | 0.50 | 0.03 | 1M | A (Z.ai) |
| GLM-5.3 | Open | 1.40 | 4.40 | 0.26 | 1M (output 128K) | A (Z.ai) |
| DeepSeek V4-Pro | Open | 0.66 (peak 1.32) | 1.98 (peak 3.96) | 0.022 | 1M | A (DeepSeek) |
| Qwen3.8-Max (China) | Open | 2.00 | 6.00 | — | 1M | A (Alibaba) |
| Qwen4-Max (Intl) | Open | 1.50 | 4.50 | — | 1M | A (Alibaba) |
| Kimi K3.1-Pro | Open (conditional) | 2.00 | 10.00 | — | 1M | B |
| MiniMax M2.5 | Open | 0.30 | 1.20 | — | 1M | B |
| **GPT-6.1 Nano** | Closed | 0.10 | 0.40 | 0.01 | 200K | B |
| **GPT-6.1 Mini** | Closed | 0.40 | 1.60 | 0.04 | 400K | B |
| **GPT-6.1 Sol** | Closed | 2.00 | 10.00 | 0.20 | 400K | B |
| **Claude Haiku 5.5** | Closed | 0.40 | 2.00 | 0.04 | 200K | B |
| **Claude Sonnet 5.5** | Closed | 2.00 | 10.00 | 0.20 | 500K | B |
| **Claude Opus 5.5** | Closed | 5.00 | 25.00 | 0.50 | 500K | B |
| **Gemini 3.5 Flash-Lite** | Closed | 0.10 | 0.40 | 0.025 | 1M | B |
| **Gemini 3.5 Flash** | Closed | 0.30 | 2.50 | 0.075 | 1M | B |
| **Gemini 3.5 Pro** | Closed | 1.25 / 2.50¹ | 10.00 / 15.00¹ | 0.31 | 2M | B |
| **Grok 4 Fast** | Closed | 0.20 | 0.50 | 0.05 | 2M | B |
| **Grok 5** | Closed | 3.00 | 15.00 | 0.75 | 256K | B |
| **Mistral Medium 3.5 (commercial API)** | Closed | 0.40 | 2.00 | — | 128K | B |
| **Mistral Large 4 (commercial API)** | Closed | 2.00 | 6.00 | — | 128K | B |
| **Cohere Command A** | Closed | 2.50 | 10.00 | — | 256K | B |
| **Amazon Nova Pro** | Closed | 0.80 | 3.20 | — | 300K | B |

¹ Gemini 3.5 Pro is tiered by context: ≤200K tokens $1.25/$10, >200K $2.50/$15.

Reference: DeepSeek's peak window is UTC 01:00–04:00 and 06:00–10:00 on weekdays (Beijing 09–12 and 14–18), when prices double. Scheduling batch jobs off-peak halves the cost.

### 3.2 Cache and Batch Discounts (the real cost driver for agents)

| Vendor/channel | Cache-read discount | Cache-write price | Batch discount | Notes |
|---|---|---|---|---|
| OpenAI | ~10% of input (90% off) | Same as input | 50% (within 24h) | Automatic caching on >1024-token prefixes |
| Anthropic | ~10% of input | 1.25× (5 min) / 2× (1 hr) | 50% | Cache writes cost extra; pays off in long sessions |
| Google Gemini | ~25% of input (varies) | Billed by storage duration | 50% | Explicit context caching |
| DeepSeek | 0.003 vs 0.15 (~98% off) | Same as input | No separate batch; off-peak half price | Time-of-day pricing is a hidden discount |
| Zhipu GLM | 0.26 vs 1.40 (~81% off) | Same as input | Batch API available | Hit rate determines effective price |
| Alibaba Qwen | Implicit cache 40–80% off | — | Batch inference | Model/region dependent |
| Groq | No public cache | — | None | Wins on low price + ultra-low latency |
| Together / Fireworks | Prompt cache (beta) ~50% | — | Some models | Positioned on cheap + high throughput |

**Conclusion:** For input-heavy workloads (coding agents, RAG, long system prompts), **cache-hit rate affects the bill more than model choice.** Pushing prefix-cache hit rate to 80%+ can cut the bill by another order of magnitude.

### 3.3 Subscriptions / Seats (priced per person, not per token)

| Vendor / plan | Price | Quota/form | Enterprise features | Notes |
|---|---|---|---|---|
| GLM Coding Plan Team Standard | ¥598/mo (annual ¥538.2) | 66,000 credits/week (15,000/5h) | Seat management, usage dashboard, IP allowlist, consolidated invoicing | Plan key separate from standard API key; official coding/office tools only |
| GLM Coding Plan Team Advanced | ¥1,198/mo (annual ¥1,078.2) | 155,000 credits/week (35,000/5h) | + frontier early access, peak priority | Min. 2 seats |
| ChatGPT Business (OpenAI) | ~$25–30/seat/mo | Per seat, generous caps | Admin console, SSO, no training (Enterprise) | Enterprise custom quote |
| Claude Team / Enterprise | ~$25–30/seat (Team); Enterprise custom | Higher quota + project mgmt | SSO, audit, data isolation | Max personal $100–200/mo |
| Google Gemini (Workspace/Enterprise) | ~$20–30/seat/mo | Bundled with Workspace | Admin console, DLP | Tight Workspace integration |
| DeepSeek / Kimi coding plans | ¥99–399/mo (personal) / team custom | Credits or counts | Team seat management | Rules vary; read terms |

Trend: **"open model + monthly credits" is replacing per-token pricing for dev teams**, while closed vendors lock customers with "seats + enterprise compliance." The key is whether per-person daily usage is steady — heavy coding users save on subscriptions; light users save on per-token.

### 3.4 Provisioned / Committed Throughput

| Channel | Form | Typical savings | Minimum | Signal to adopt |
|---|---|---|---|---|
| OpenAI (Azure PTU / reservation) | Per PTU/hour or committed spend | 30–50% at steady load | Monthly/annual commitment | Peak utilization >60% |
| Anthropic (Bedrock Provisioned) | Model units/hour | 30–50% | Commitment term | Steady coding/support |
| Google Vertex (Provisioned Throughput) | Per unit/hour | 30–50% | Commitment term | Steady inference |
| AWS Bedrock Provisioned Throughput | Model Units | Model-dependent | 1 month+ | Compliance + steady |
| Together / Fireworks dedicated | Per GPU-hour | Lower at high throughput | Day/month | Teams running their own stack |

**Decision line:** Run on-demand for 4–6 weeks, measure daily/peak utilization. Only commit when **utilization is steadily >60% for 1+ month**; otherwise on-demand is more flexible. Below ~50% utilization, provisioning is almost certainly more expensive.

### 3.5 Free Tier / Open Weights

- **Open weights are free:** DeepSeek (MIT), gpt-oss (Apache-2.0), Gemma 4 (Apache-2.0), Qwen Community (Apache-2.0) can be downloaded and self-hosted freely.
- **Closed free tiers:** Gemini API has a free tier (rate/model-limited); Groq has a free tier; OpenRouter has free models; Together/Fireworks offer $1–5 trial credit.
- **China vendor credits:** DeepSeek / Zhipu / Alibaba often give new-user credit or free quota.
- **Caveat:** Free tiers usually have no SLA, are rate-limited, and may use data for improvement (terms vary) — prototyping/evaluation only.

### 3.6 Self-Host / Private Deployment

See Section 6 (enterprise self-hosting and break-even). Core point: **free weights ≠ free runtime** — cost = GPU amortization + power + datacenter + MLOps (0.5–1 FTE).

### 3.7 Billing-Mode Decision Table

| Your situation | First choice | Second choice | Avoid |
|---|---|---|---|
| Prototype / evaluation / unknown volume | Free tier + on-demand | Cheapest-tier API | Provisioning, self-host |
| General office Q&A (low volume) | Cheapest-tier on-demand (Qwen3.7-Flash / Flash-Lite) | Subscription | Frontier API |
| Coding agent (mid/high volume, long context) | Cheap tier + high cache hit | Seat subscription | Frontier without cache |
| Offline batch (eval/generation) | Batch 50% off | Off-peak time-of-day | Realtime frontier |
| Steady high load (enterprise) | Provisioned/committed 30–50% off | Self-host open weights | Pure on-demand |
| Data residency / compliance | Self-host / private | Dedicated cloud hosting | Public API |
| Resale / MaaS business | MIT/Apache models (read LICENSE) | Commercial license | Weights with MaaS clauses |

---

## 4. Overseas Open-Weight Hosting Price Comparison (fills the v1 gap)

> v1 only listed overseas models under "licenses," not "pricing." Reason: Meta / Mistral / Google sell open weights mainly through **third-party hosting**; official direct APIs are limited, prices are fragmented, and promos are frequent. This section levels the per-million-token price of the same model across hosts.

### 4.1 Why Overseas Open Weights Have No Clean "Official Price"

1. **The model is "free weights + paid hosting":** Meta (Llama), Mistral, Google (Gemma) mostly monetize via cloud/host partnerships and ecosystem, not direct API.
2. **Hosts price very differently:** Groq sells ultra-low latency on its LPU, DeepInfra undercuts on price, Bedrock charges a 2–4× "enterprise compliance" premium, Together/Fireworks sit in between.
3. **Frequent promos, no commitment:** DeepInfra/Together often run 50–70% promos; the same model costs different amounts at different times.
4. **Multiple versions/quantizations:** FP8/FP4/INT4 affect both price and quality — verify the host's exact variant.

### 4.2 Model × Host Price Matrix (input / output, $/M tokens, 2026-11 snapshot)

**Llama 4 Maverick (400B/17B active)**

| Host | Input | Output | Notes |
|---|---:|---:|---|
| DeepInfra | 0.20 | 0.60 | Cheapest; frequent promos |
| Fireworks | 0.22 | 0.88 | Low latency, good throughput |
| AWS Bedrock | 0.24 | 0.97 | Enterprise compliance, full ecosystem |
| Together | 0.27 | 0.85 | Broad catalog, stable |
| Groq | 0.27 | 0.85 | Ultra-low latency (LPU) |
| OpenRouter (best route) | 0.20–0.27 | 0.60–0.85 | Aggregator |

**Llama 4 Scout (109B/17B active)**

| Host | Input | Output |
|---|---:|---:|
| DeepInfra | 0.10 | 0.30 |
| Groq | 0.11 | 0.34 |
| Fireworks | 0.15 | 0.60 |
| AWS Bedrock | 0.17 | 0.66 |
| Together | 0.18 | 0.59 |

**gpt-oss-120b (Apache-2.0)**

| Host | Input | Output | Notes |
|---|---:|---:|---|
| DeepInfra | 0.10 | 0.50 | Cheapest with promo |
| Together | 0.15 | 0.60 | Stable |
| Fireworks | 0.15 | 0.60 | Low latency |
| AWS Bedrock | 0.15 | 0.60 | Compliance |
| Groq | 0.15 | 0.75 | Fastest; higher output price |
| OpenRouter | 0.10–0.15 | 0.50–0.75 | Aggregator |

**gpt-oss-20b (Apache-2.0)**

| Host | Input | Output |
|---|---:|---:|
| DeepInfra | 0.04 | 0.18 |
| Together | 0.05 | 0.20 |
| Fireworks | 0.05 | 0.20 |
| AWS Bedrock | 0.07 | 0.30 |
| Groq | 0.075 | 0.30 |

**Mistral Large 3 (open weights)**

| Host | Input | Output |
|---|---:|---:|
| Together | 1.80 | 5.40 |
| Mistral official | 2.00 | 6.00 |
| AWS Bedrock | 2.00 | 6.00 |
| Fireworks | 2.00 | 6.00 |

**Gemma 4 27B (Apache-2.0)**

| Host | Input | Output |
|---|---:|---:|
| DeepInfra | 0.08 | 0.25 |
| Together | 0.10 | 0.30 |
| Fireworks | 0.10 | 0.40 |
| Groq | 0.10 | 0.40 |

**Qwen3-235B-A22B (Apache-2.0)**

| Host | Input | Output |
|---|---:|---:|
| DeepInfra | 0.18 | 0.55 |
| Together | 0.20 | 0.60 |
| Fireworks | 0.22 | 0.88 |
| AWS Bedrock | 0.24 | 0.97 |

**DeepSeek V4.1-Flash (MIT)**

| Host | Input | Output | Notes |
|---|---:|---:|---|
| DeepSeek official | 0.15 | 0.60 | Baseline (off-peak) |
| DeepInfra | 0.20 | 0.80 | Cheaper third party |
| Together | 0.28 | 1.10 | ~1.8× |
| Fireworks | 0.30 | 1.20 | ~2× |
| AWS Bedrock | 0.62 | 1.85 | Cloud premium 2–4× |
| OpenRouter | 0.15–0.62 | 0.60–1.85 | Route-dependent |

### 4.3 Spread and Selection Notes

- **Same-model host spread is 1.5–2.5×:** output spreads are usually wider than input (Groq/Bedrock output is pricier).
- **Cheapest ≠ best fit:** DeepInfra is cheap but may queue at peak; Groq is ultra-fast but has a limited catalog and pricier output; Bedrock costs 2–4× but offers compliance/audit/private connectivity.
- **The savings combo:** cheap host (DeepInfra/Together) + high cache hit + batch (where supported) + off-peak scheduling.
- **Cloud premium is a "compliance tax":** Using open models via Bedrock/Vertex inside AWS/Azure/GCP folds procurement, security, and billing into the cloud contract — pricier but simpler.

---

## 5. Open vs Closed: Same-Workload Cost Comparison

### 5.1 Price Bands (input price, $/M tokens)

| Band | Input range | Representative models |
|---|---|---|
| Ultra-cheap | < $0.15 | Qwen3.7-Flash, Gemini 3.5 Flash-Lite, hosted gpt-oss-20b, DeepSeek cache hits |
| Cheap | $0.10–0.50 | DeepSeek V4.1-Flash, GLM-5.3-Flash, Gemini 3.5 Flash, GPT-6.1 Mini, Claude Haiku 5.5, Grok 4 Fast |
| Mid | $0.50–2.50 | DeepSeek V4-Pro, GLM-5.3, Qwen3.8-Max, GPT-6.1 Sol, Claude Sonnet 5.5, Gemini 3.5 Pro, Mistral Large 4 |
| Premium (frontier) | > $2.50 | Claude Opus 5.5 ($5), Grok 5 ($3) |

### 5.2 Three Typical Monthly Bills (estimates, incl. cache/batch)

**Scenario A: Office Q&A/writing (30M input + 6M output, no cache)**

| Model | Monthly cost ($) |
|---|---:|
| Qwen3.7-Flash | 1.56 |
| GLM-5.3-Flash | 7.50 |
| DeepSeek V4.1-Flash (off-peak) | 8.10 |
| GPT-6.1 Mini | 21.60 |
| Gemini 3.5 Flash | 24.00 |
| GLM-5.3 | 68.40 |
| Gemini 3.5 Pro (≤200K) | 97.50 |
| GPT-6.1 Sol | 120.00 |
| Claude Sonnet 5.5 | 120.00 |
| Claude Opus 5.5 | 300.00 |

**Scenario B: Coding agent (300M input, 80% cache hit; 30M output)**

| Model | Monthly cost ($) |
|---|---:|
| DeepSeek V4.1-Flash | 27.72 |
| Qwen3.8-Flash (no cache) | 54.60 |
| GPT-6.1 Mini | 81.60 |
| Gemini 3.5 Flash | 111.00 |
| GLM-5.3 | 278.40 |
| Gemini 3.5 Pro | 449.40 |
| GPT-6.1 Sol | 468.00 |
| Claude Sonnet 5.5 | 468.00 |
| Claude Opus 5.5 | 1,170.00 |

**Scenario C: Offline batch (1B input + 200M output, batch 50% off)**

| Model | Monthly cost ($) |
|---|---:|
| Qwen3.7-Flash | 26.00 |
| DeepSeek V4.1-Flash (off-peak) | 135.00 |
| GPT-6.1 Mini | 360.00 |
| Gemini 3.5 Flash | 400.00 |
| GLM-5.3 | 1,140.00 |
| Gemini 3.5 Pro | 1,625.00 |
| GPT-6.1 Sol | 2,000.00 |
| Claude Sonnet 5.5 | 2,000.00 |
| Claude Opus 5.5 | 5,000.00 |

> These are pure price comparisons under an equal-quality assumption. Real selection also weighs quality (frontier vs lightweight), context length, tool-use/vision/multimodal capability, latency, SLA, and compliance.

### 5.3 When Open, When Closed

| Dimension | Better for open weights | Better for closed API |
|---|---|---|
| Cost | Light tier + high cache + high batch volume | Only when frontier quality is needed, low volume |
| Data | Self-host/private, data must stay on-prem | Public cloud + acceptable compliance terms |
| Quality | General tasks suffice (DeepSeek/GLM/Qwen flagship) | Frontier reasoning, complex agents, multimodal |
| Flexibility | Fine-tuning, distillation, resale | No ops, turnkey |
| Ecosystem | Own inference stack (vLLM/SGLang) | Ready SDKs, tooling, managed SLA |

---

## 6. Enterprise Self-Hosting: Hardware and Break-Even

### 6.1 Frontier-Tier Self-Hosting Requirements

| Model | Params (total/active) | Weight size | Minimum hardware | Monthly cost (China procurement) |
|---|---|---|---|---|
| DeepSeek V4-Pro | 1.6T / 49B | FP4+FP8 ~831–892GB | 8×H200 / 8×B200 / 8×B300 / 4×GB300; H100 needs 12 cards across 2 nodes | 8×H100 purchase ~¥110k/mo; public cloud on-demand ~¥33k/mo |
| GLM-5.3 | 744B / 40B | FP8 ~755GB (~614GB usable VRAM) | 4×H200 or 4×RTX PRO 6000 | 4-card node ~¥30–50k/mo (cloud) |
| Qwen3.8-2.4T-A95B | 2.4T / 95B | FP8 ~2.4TB | ~24× 80GB-class cards (FP8) | Only top-tier enterprises self-host |
| DeepSeek V4.1-Flash | 552B backbone+196B memory / 8–16B active | Mixed precision ~510GB | 2×H200 or 4×RTX PRO 6000; 8× DGX Spark cluster (~125 tok/s) | Between the two above |

Cost reference (18-GPU benchmark, China procurement): 8× Ascend 910B ~¥38k/mo (cheapest procurable); 8× L40S ~¥49k purchase / ~¥19k cloud; 8× H100 ~¥110k purchase / ~¥33k cloud. H200/B200 are export-controlled; domestically 910B/L20 substitutes dominate.

### 6.2 Break-Even

**Formula: break-even throughput = GPU hourly price ÷ blended per-token price.**

- Single dedicated H100 (70B class, ~$2,000–2,500/mo): needs ~50M tokens/day to break even with mid-tier API; below 15–20M/day, proxy the API.
- H100 node $30k amortized over 36 months + $0.15/M API benchmark: self-hosting starts to win at 6.9–14.6B tokens/month.
- Industry rule of thumb: **below ~$50k/month API spend, fixed self-host cost (GPU + power + 0.5–1 MLOps) doesn't amortize.**

---

## 7. Personal / Small-Team Setup

### 7.1 Direct API (cheapest)

| Need | Recommendation | Monthly cost estimate (30M input + 6M output) |
|---|---|---|
| General office Q&A/writing | Qwen3.7-Flash (¥0.2/¥0.8) | ~¥12 |
| Coding/agent high-frequency | GLM-5.3-Flash or DeepSeek V4.1-Flash off-peak | ~$8–15 |
| Frontier quality | GLM-5.3 / Qwen3.8-Max | ~¥100–200 |
| Turnkey closed-source | GPT-6.1 Mini / Gemini 3.5 Flash | ~$20–30 |
| Monthly office/coding team | GLM Coding Plan Team Standard ¥598/seat or similar | Per seat |

Free quota: Gemma 4 and some transcription models offer $5 starter credit; Gemini/Groq have free tiers; DeepSeek/GLM often give new-user credit.

### 7.2 Local Self-Hosting (one-time hardware, no token fee)

| Config | What it runs | Cost |
|---|---|---|
| Single 4090/5090 (32GB) INT4 | 27B class (Qwen3.8-27B etc.) fully, or 32B quantized | ~¥20–25k; power negligible |
| 8× 4090 workstation | 70B class (Llama 3.3 70B etc.) INT4 | ¥250–350k, 3-yr amortization ~¥7–10k/mo + power ¥2–4k/mo |
| 128GB unified memory (Mac Studio / AI Max+ 395) | Qwen3.8-Flash-Next 125B (NVFP4, needs tuning); GLM-5.3-Flash only 1–2 bit GGUF, ~10 tok/s | ¥50–80k |
| Rent single GPU (4090 $0.33/h ≈ $237/mo; A100 $1.49/h ≈ $1,073/mo) | Compromise if avoiding hardware | Monthly |
| Ollama cloud tags | DeepSeek V4-Pro / V4.1-Flash hosted | Ollama cloud billing, between self-host and API |

**The small-team (3–10 people) math:** Unless daily token volume is large, the order "pay-as-you-go API (¥tens–hundreds/mo) > subscription (¥600–1,200/person/mo) > buying GPUs (¥20k+)" holds. The real reason to buy hardware is data residency (compliance/secrecy) or offline use, not saving money.

---

## 8. Selection Recommendations (by scenario)

1. **Enterprise SaaS integration, volume unknown:** Start with official APIs (DeepSeek V4.1-Flash off-peak + cache, or GLM-5.3 flagship); push prefix-cache hit rate to 80%+ to cut the bill by another order of magnitude.
2. **Coding/office agent teams (10–100):** GLM Coding Plan Team (¥598–1,198/seat/mo) or DeepSeek-style subscriptions; no training on data + IP allowlist + consolidated invoicing covers enterprise compliance. Light users switch to "cheap-tier API + cache."
3. **>1.5B tokens/month with 8× H200/910B available:** Self-host DeepSeek V4.1-Flash (MIT, no commercial conditions) for steady traffic, API for peak; use SGLang/vLLM (Qwen3.8 needs vLLM ≥ 0.31 — check version before installing).
4. **Data residency/on-prem compliance:** 8× Ascend 910B ~¥38k/mo runs 32B class; where no compliant domestic path exists for frontier models, use domestic cloud APIs (Alibaba Bailian/Volcano/Baidu).
5. **Frontier quality / complex agents / multimodal:** Closed flagships Claude Sonnet 5.5 / Opus 5.5, GPT-6.1 Sol, Gemini 3.5 Pro; use cache + batch to control cost and downgrade subtasks to Haiku/Mini/Flash.
6. **Resale/MaaS intent:** Read the target LICENSE word by word — Kimi, GLM, Qwen Community, Mistral all have MaaS clauses; MIT/Apache models (DeepSeek, gpt-oss, Gemma 4, Nemotron) can be resold freely.
7. **EU entities:** Avoid the Llama 4 multimodal and ERNIE 5.5 Flash Base licensing gaps.
8. **Overseas open-weight deployment:** Price-first → DeepInfra/Together; latency-first → Groq/Cerebras; compliance-first → AWS Bedrock / Azure / Vertex (accept 2–4× premium).

---

## 9. Sources and Reliability Grading

### 9.1 Source Grading

| Grade | Definition | Applies to |
|---|---|---|
| A (high) | Vendor official pricing page, directly verifiable | DeepSeek, Zhipu/Z.ai, Alibaba Bailian, Mistral official |
| B (medium) | Third-party trackers/aggregators; vendor not public or fragmented | OpenAI/Anthropic/Google/xAI tiered prices, overseas hosting prices |
| C (estimate) | Media estimates, industry heuristics, hardware amortization | Self-host cost, break-even, GPU monthly cost |

### 9.2 Reference Links

- DeepSeek official pricing: `api-docs.deepseek.com/quick_start/pricing` (directly verified)
- Zhipu BigModel / docs.bigmodel.cn: GLM Coding Plan (manual check 2026-12-08)
- Alibaba Bailian model-pricing (Qwen family)
- OpenAI Pricing: `openai.com/api/pricing` (GPT-6.1 tiers, grade B)
- Anthropic Pricing: `anthropic.com/pricing` (Claude 5.5 family, cache/batch, grade B)
- Google Gemini Pricing: `ai.google.dev/pricing` (Gemini 3.5 family, grade B)
- xAI / Grok Pricing (Grok 5 / 4 Fast, grade B)
- Mistral Pricing (commercial API vs open weights, grade B)
- gpuwerk.com/open-weight-model-licenses (17 license texts, checked 2026-11-07)
- 9to5ai.tech / llm.build license comparisons (2026-10-08 / 11-28)
- tandiu.cn/enterprise-ai (18-GPU enterprise cost model), mirrorfrog, bex.co, srcshow (break-even methodology)
- quantacloud / vLLM recipes / NVIDIA NIM docs (DeepSeek V4-Pro hardware matrix)
- llmprice.gitlab.io, llmpricing.dev, noometry, apiprice.app (cross-vendor price tracking, synced mid-Nov to 2026-12-09)
- Together / Fireworks / Groq / DeepInfra / OpenRouter official pricing pages (overseas hosting, grade B)

### 9.3 Pre-Purchase Checklist

1. Open the target model's **official pricing page** and verify input/output/cache/time-of-day columns.
2. Use the last 4 weeks of real traffic to compute input:output ratio and cache-hit rate, then apply prices.
3. For overseas hosted models, compare at least 3 hosts (DeepInfra / Together / Bedrock) and confirm whether promo pricing has a commitment term.
4. For subscriptions, confirm: quota limited to official tools, overage price, and whether it can back an API.
5. For self-hosting, recompute with "GPU amortization over 36 months + power + 0.5–1 MLOps" — not just the card price.

> Note: Third-party estimates (tandiu, quantacloud, etc.) are approximations; re-verify against current quotes and measured throughput before procurement. Promo prices (DeepInfra, etc.) have no commitment period. Closed-source tiered prices and overseas hosting prices are a 2026-11 snapshot; defer to the vendor's current page.
