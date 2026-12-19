# Foundation Models + Product Line 02: Developer & Agent Platform

**Audit-Ready Launch Inventory & Strategic Synthesis (March 2023 – December 15, 2026)**

> **Companion Interactive Visual:** [index.html](./index.html) — Modeled directly on the `claude-apps` visual case study design system (`https://agentproductnews.com/case-studies/anthropic/claude-apps`), featuring an interactive causal chronology timeline (Visual 01) and a log-scale model cadence & pricing explorer (Visual 02).  
> **Scope Constraint:** Strictly Anthropic-only launch and platform facts pulled from verified documents inside `/Users/tao/0_Projects/d_AI_Agent_Landscape`. No external web facts or unverified metrics are added; rival numbers appear only where embedded inside verified Anthropic benchmarks, market-share citations, or open-standard adoption records.

---

## Executive Summary

Across 45 months (March 14, 2023 – December 15, 2026), Anthropic turned its **Foundation Models** (31 distinct releases, accelerating **2.6×** from 5/year in 2023 to 13/year in 2026) and **Product Line 02: Developer & Agent Platform** (17 core milestones) into its primary enterprise growth engine:

- **Four Foundation Model Waves** successively unlocked new platform layers: **(1)** long-context `100K/200K` models → raw API & Bedrock; **(2)** `Claude 3` / `3.5 Sonnet` coding & vision leap → Prompt Caching, Computer Use & MCP; **(3)** `3.7 Thinking` / `Claude 4` / `Opus 4.5` (`-67%` price) → Thinking Budgets, Server Tools, Agent SDK & Skills; **(4)** `Opus 4.6 (1M)` → `5.5` / `Haiku 5.5 ($0.10)` / `Fable 5.2 ($8)` → Managed Agents, Self-Hosted VPC Runtime & Auto Model Router.
- **Enterprise & Ecosystem Proof:** **`55%`** of enterprise LLM API spend (Menlo Ventures, Nov 2026, up from 12% in 2023) **`[Measured]`**, **`58.1%`** of US corporate token spend (Ramp AI Index, week ending Dec 11, 2026) **`[Measured]`**, **`10,000+`** public MCP servers (`97M+` monthly SDK downloads) **`[Measured]`**, and **`70+`** platforms integrating Agent Skills **`[Measured]`**.
- **Pricing & Cadence Shift:** Opus input list price fell **`-73%`** (`$15 → $4`), Sonnet fell **`-33%`** (`$3 → $2`), Haiku jumped `4×` (`$0.25 → $1`) then dropped **`-90%`** (`$1 → $0.10`), while the new Fable/Mythos tier opened at `$10/$50` (`$8/$40` by Fable 5.2)—creating an **`80×` API input price spread (`$0.10` to `$8.00`)** that directly necessitated the Dec 2026 Auto Model Router beta.

### Epistemic Tag Key

| Tag | Meaning |
|---|---|
| **`[Observed]`** | Documented launch, price, availability change, or official policy announcement. |
| **`[Measured]`** | Reported benchmark, cost delta, or third-party market metric with defined scope/population. |
| **`[Inferred]`** | Strategic pattern or causal linkage interpreted across multiple verified releases. |
| **`[Unknown]`** | Metric or internal rationale not publicly disclosed in the workspace source files. |

---

## Primary Workspace Sources

- [Anthropic Product and Launch Tracker (Mar 2023 – Dec 2026)](file:///Users/tao/0_Projects/d_AI_Agent_Landscape/Anthropic%20Product%20and%20Launch%20Tracker,%20Sep%202023%20to%20Dec%202026/anthropic-product-launch-tracker-mar-2023-dec-2026.md)
- [Anthropic Product Strategy Deep Dive (Mar 2023 – Dec 2026)](file:///Users/tao/0_Projects/d_AI_Agent_Landscape/Anthropic%20Product%20Strategy%20Deep%20Dive,%20Mar%202023%20to%20Dec%202026.md)
- [The Evolution of Anthropic Case Study](file:///Users/tao/0_Projects/d_AI_Agent_Landscape/1_The%20Evolution%20of%20Anthropic%20Case%20Study/the-evolution-of-anthropic-case-study.md)
- [Interactive 8-Lane Portfolio Overview (`index.html`)](file:///Users/tao/0_Projects/d_AI_Agent_Landscape/1_The%20Evolution%20of%20Anthropic%20Case%20Study/index.html)
- [Fall 2026 AI Agent Landscape](file:///Users/tao/0_Projects/d_AI_Agent_Landscape/z_Fall%202026%20AI%20Agent%20Landscape/ai-agent-landscape-fall-2026.md) *(strictly Anthropic's Self-Hosted Claude Managed Agents entry, Nov 12, 2026)*

---

## Part 1: Foundation Model Launches (Mar 2023 – Dec 2026 · 31 Distinct Releases)

Counting follows the workspace tracker and `fig02_model_cadence_and_pricing.png`: **5 (2023) + 6 (2024) + 7 (2025) + 13 (2026) = 31 distinct launches**. Paired Fable/Mythos announcements (same underlying model with different safeguard/gating tiers) are counted as **1 release** each (`Mythos Preview`, `Fable/Mythos 5`, `Fable/Mythos 5.1`, `Fable/Mythos 5.2`).

### 2023 — Wave ①: Long-Context Foundation (5 Models)

| # | Date | Model / Tier | API List Price (In / Out per 1M) | Key Capabilities & Verified Benchmarks | Strategic Platform Unlock | Tag |
|---|---|---|---|---|---|---|
| 1 | Mar 14, 2023 | **Claude** (1.0 / 1.3 baseline) | Partner/API rollout *(list price N/A in tracker)* | Safer, more steerable instruction-following; launched via API + closed alpha (Notion, Quora, DuckDuckGo). | Seeded commercial API & Amazon Bedrock launch (Apr 13). | `[Observed]` |
| 2 | Mar 14, 2023 | **Claude Instant** (1.0 / 1.1) | Faster, lower-cost tier *(list price N/A in tracker)* | High-throughput, lightweight sibling for latency-sensitive workloads. | Established multi-tier speed-vs-quality positioning from day one. | `[Observed]` |
| 3 | Jul 11, 2023 | **Claude 2** | Unchanged from Claude 1.3 | 100K-token prompts; 76.5% Bar MC (vs 73.0% 1.3), 71.2% HumanEval (vs 56.0%), 88.0% GSM8K (vs 85.2%). | Launched `claude.ai` beta & GA on Amazon Bedrock (Aug–Sep). | `[Measured]` |
| 4 | Aug 9, 2023 | **Claude Instant 1.2** | Cheap tier refreshed | 58.7% Codex eval (vs 52.8% 1.1), 86.7% GSM8K (vs 80.9%); lower hallucination & stronger jailbreak resistance. | Kept low-cost API tier competitive with Claude 2 learnings. | `[Measured]` |
| 5 | Nov 21, 2023 | **Claude 2.1** | API refresh | **200K-token context**, 2× fewer false statements vs 2.0, **beta tool use**, system prompts, Workbench. | First structured tool-calling primitive & Workbench dev console. | `[Measured]` |

### 2024 — Wave ②: Multi-Tier Vision, Coding Lead & GUI Readiness (6 Models)

| # | Date | Model / Tier | API List Price (In / Out per 1M) | Key Capabilities & Verified Benchmarks | Strategic Platform Unlock | Tag |
|---|---|---|---|---|---|---|
| 6 | Mar 4, 2024 | **Claude 3 Opus** | `$15 / $75` | Flagship tier, multimodal vision, 200K context. | Established Opus / Sonnet / Haiku 3-tier naming standard. | `[Observed]` |
| 7 | Mar 4, 2024 | **Claude 3 Sonnet** | `$3 / $15` | Balanced mid-tier, multimodal vision, 200K context. | Anchored default enterprise balance of speed, cost, and accuracy. | `[Observed]` |
| 8 | Mar 13, 2024 | **Claude 3 Haiku** | `$0.25 / $1.25` | Fast/low-cost tier, multimodal vision, 200K context. | Lowest-cost Haiku baseline before Nov '24 capability repricing. | `[Observed]` |
| 9 | Jun 20, 2024 | **Claude 3.5 Sonnet** | `$3 / $15` | **64%** internal agentic coding eval (vs 38% Opus 3) at 2× speed. *(Note: Jun 20 Reuters/notes vs Jun 21 Anthropic page.)* | Made coding-agent reliability & Prompt Caching (-90%) urgent. | `[Measured]` |
| 10 | Oct 22, 2024 | **Claude 3.5 Sonnet (upgraded)** | `$3 / $15` | **49.0% SWE-bench Verified** (ahead of o1-preview); **14.9% OSWorld** (vs 7.8% next-best). | Directly enabled **Computer Use public beta** pixel GUI control. | `[Measured]` |
| 11 | Oct 22 / Nov 4, 2024 | **Claude 3.5 Haiku** | `$1 / $5` *(4× hike vs 3 Haiku)* | Announced Oct 22; priced Nov 4 "to reflect its increase in intelligence." | Priced by capability rather than tier name (later reversed in 2026). | `[Observed]` |

### 2025 — Wave ③: Hybrid Reasoning, Long-Horizon Endurance & Opus Reset (7 Models)

| # | Date | Model / Tier | API List Price (In / Out per 1M) | Key Capabilities & Verified Benchmarks | Strategic Platform Unlock | Tag |
|---|---|---|---|---|---|---|
| 12 | Feb 24, 2025 | **Claude 3.7 Sonnet** | `$3 / $15` | First **hybrid reasoning model** with developer-controllable visible thinking budget. | Unlocked **Extended Thinking budgets** + Claude Code Preview same day. | `[Observed]` |
| 13 | May 22, 2025 | **Claude Opus 4** | `$15 / $75` | Long-horizon agent endurance; **ASL-3 protections** activated. | Anchored Claude Code GA, Code Exec, MCP Connector & Files API. | `[Observed]` |
| 14 | May 22, 2025 | **Claude Sonnet 4** | `$3 / $15` | **72.7% SWE-bench Verified** (vs o3 69.1%, Gemini 2.5 Pro 63.2%, GPT-4.1 54.6%). | Production workhorse for multi-step server-side tool loops. | `[Measured]` |
| 15 | Aug 5, 2025 | **Claude Opus 4.1** | `$15 / $75` | **74.5% SWE-bench Verified**. | Incremental coding/agent reliability lift before 4.5 wave. | `[Measured]` |
| 16 | Sep 29, 2025 | **Claude Sonnet 4.5** | `$3 / $15` | **77.2% SWE-bench Verified**, **61.4% OSWorld** (4.1× jump from 14.9%). | Shipped alongside **Claude Agent SDK**, making desktop/code agents reliable. | `[Measured]` |
| 17 | Oct 15, 2025 | **Claude Haiku 4.5** | `$1 / $5` | Fast sub-tier refresh ahead of Agent Skills. | Cost-effective execution engine for high-volume subagents. | `[Observed]` |
| 18 | Nov 24, 2025 | **Claude Opus 4.5** | `$5 / $25` *(-67% vs $15/$75)* | Matched Sonnet 4.5's best SWE-bench score using **76% fewer output tokens**. | Biggest flagship price reset; made Opus-class multi-agent loops affordable. | `[Measured]` |

### 2026 — Wave ④: 1M Context, 2.6× Cadence, 80× Spread & Gated Frontier (13 Models)

| # | Date | Model / Tier | API List Price (In / Out per 1M) | Key Capabilities & Verified Benchmarks | Strategic Platform Unlock | Tag |
|---|---|---|---|---|---|---|
| 19 | Feb 5, 2026 | **Claude Opus 4.6** | `$5 / $25` | **1M-token context (beta)**, **adaptive thinking**, agent teams, +144 Elo vs GPT-5.2 on GDPval-AA. | Dynamic reasoning + monorepo context ahead of Managed Agents. | `[Measured]` |
| 20 | Feb 17, 2026 | **Claude Sonnet 4.6** | `$3 / $15` | Preferred over Opus 4.5 in **59%** of comparisons (Anthropic-reported). | Mid-tier catch-up compressing the Opus-vs-Sonnet gap. | `[Measured]` |
| 21 | Apr 7, 2026 | **Claude Mythos Preview** | *Restricted (Glasswing)* | **93.9% SWE-bench Verified** (vs 80.8% Opus 4.6). First model withheld from general release. | Established access control / safety gating as a platform tier. | `[Measured]` |
| 22 | Apr 16, 2026 | **Claude Opus 4.7** | `$5 / $25` | Added **`xhigh` effort level** for granular cost-vs-quality control. | Developer effort knobs shipped 8 days after Managed Agents beta. | `[Observed]` |
| 23 | May 28, 2026 | **Claude Opus 4.8** | `$5 / $25` | ~4× less likely than Opus 4.7 to leave code flaws unremarked. | Higher-signal automated review/audit reliability. | `[Measured]` |
| 24 | Jun 9, 2026 | **Claude Fable 5 & Mythos 5** | `$10 / $50` *(Mythos gated)* | New tier above Opus; Fable routes risky cyber/bio/distillation prompts to Opus 4.8. *Suspended Jun 12–Jul 1 (export controls).* | Dual-tier safety routing + proved regulatory dependency risk. | `[Observed]` |
| 25 | Jun 30, 2026 | **Claude Sonnet 5** | `$2 / $10` *(-33% vs $3/$15)* | Lowered balanced workhorse pricing below the 2024–2025 `$3/$15` floor. | Widened mid-tier economic headroom for production agents. | `[Observed]` |
| 26 | Jul 24, 2026 | **Claude Opus 5** | `$5 / $25` | Close to Fable 5 capability at half the list price. | Reinforced Opus as the recommended everyday flagship workhorse. | `[Observed]` |
| 27 | Sep 1, 2026 | **Claude Fable 5.1 & Mythos 5.1** | `$10 / $50` *(cache read -75% to $0.25)* | Terminal-Bench 4.0: **55.8%** (vs GPT-5.6 Sol 37.3%). *(Note: Sep 1 release notes/Wiki vs Sep 15 newsroom index.)* | Slashed top-tier prompt-cache reads for long agent traces. | `[Measured]` |
| 28 | Sep 22, 2026 | **Claude Opus 5.5** | `$4 / $20` *(-73% vs 3 Opus)* | 40% cheaper than Opus 5, 30% faster; Terminal-Bench 4.0: **66.4%** (vs GPT-6 Astra 57.9%). *(Note: Sep 22 Anthropic/Reuters vs Aug 31 New Runtime.)* | Anchored proactive agents (`Duet`) and enterprise token efficiency. | `[Measured]` |
| 29 | Sep 28, 2026 | **Claude Sonnet 5.5** | `$2 / $10` | Terminal-Bench 4.0: **70.6%**. | High-accuracy `$2` tier deepening routing optionality. | `[Measured]` |
| 30 | Oct 7, 2026 | **Claude Haiku 5.5** | `$0.10 / $0.50` *(≤100K prompt)* | **-90%** vs Haiku 4.5 ($1/$5); ultra-cheap subagent/polling tier. | Created **80× API input spread** (`$0.10` to `$8.00`) vs Fable 5.2. | `[Observed]` |
| 31 | Nov 9, 2026 | **Claude Fable 5.2 & Mythos 5.2** | `$8 / $40` *(-20% vs Fable 5)* | FrontierCode 2.0: **49.1%**, SWE v2: **69.9%** (vs GPT-6 Astra 42.8% / 65.5%); AutomationBench: **51.4%** (vs Gemini 4 Carbon 53.9%). | Top commercial tier reached price/benchmark parity with rival flagships. | `[Measured]` |

---

## Part 2: Product Line 02 — Developer & Agent Platform Launches (Mar 2023 – Dec 2026 · 17 Milestones)

| # | Date | Platform Launch | Stage | Hero? | Developer / Agent Bottleneck Solved | What Anthropic Shipped | Evidence / Outcome | Model Wave | Tag |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Mar 14, 2023 | **Claude API** | Stage 1 · 2023 | Pin | Enterprises lacked safer, steerable programmatic LLM access. | First commercial product (API + Slack beta Mar 30) ahead of `claude.ai` consumer web chat. | Closed alpha with Notion, Quora (Poe) & DuckDuckGo; B2B-first DNA. | Wave ① | `[Observed]` |
| 2 | Apr 13, 2023 | **Amazon Bedrock** | Stage 1 · 2023 | Pin | Large enterprises stalled on standalone AI vendor contracts and cloud governance. | Day-one AWS foundation model launch (GA Sep 28, 2023) following Google Cloud selection (Feb 3, 2023). | Established multi-cloud procurement rails from month two. | Wave ① | `[Observed]` |
| 3 | May 11, 2023 | **100K Context Window API** | Stage 1 · 2023 | Pin | Standard 4K–8K windows forced brittle document chunking and lost cross-doc reasoning. | Expanded context from 9K → **100K tokens** (~75,000 words; *The Great Gatsby* parsed in 22s). | First major product differentiator (~3× GPT-4's 32K window). | Wave ① | `[Measured]` |
| 4 | Nov 21, 2023 | **200K Context + Beta Tool Use** | Stage 1 · 2023 | Pin | Models couldn't call external APIs reliably or ingest massive codebases/contracts. | 200K window, **beta Tool Use**, system prompts, and **Workbench** console with Claude 2.1. | 2× fewer false statements vs 2.0; seeded structured agent loops. | Wave ① | `[Measured]` |
| 5 | Aug 14, 2024 | **Prompt Caching** *(GA Dec 17)* | Stage 2 · 2024 | Pin | Resending long codebases and project context on every API turn was slow and costly. | Cached prompt prefix reads priced at **10% of base input cost**. | Up to **-90% cost** and **-85% latency**; made stateful agents viable. | Wave ② | `[Measured]` |
| 6 | Oct 22, 2024 | **Computer Use (Public Beta)** | Stage 2 · 2024 | Pin | Legacy desktop and enterprise software lacked APIs for automation. | Screenshot + mouse/keyboard pixel-level GUI control bundled with upgraded 3.5 Sonnet. | **14.9% OSWorld** vs 7.8% next-best; rival GUI agents followed in ~3 mo. | Wave ② | `[Measured]` |
| 7 | Nov 25, 2024 | **MCP Open-Sourced** | Stage 2 · 2024 | **★ Hero** | Every AI tool required bespoke `N×M` custom data/tool integrations. | Open-sourced **Model Context Protocol (MCP)** spec and SDKs for universal connectivity. | **10,000+ public servers**, **97M+ monthly SDK downloads**; OpenAI adopted Mar '25. | Wave ② | `[Measured]` |
| 8 | Feb 24, 2025 | **Extended Thinking Budgets** | Stage 3 · 2025 | Pin | Fixed reasoning depth wasted tokens on simple steps or failed hard multi-step tasks. | Developer-configurable visible thinking token budget on Claude 3.7 Sonnet. | Shipped exact same day as Claude Code research preview. | Wave ③ | `[Observed]` |
| 9 | May 22, 2025 | **Code Exec, Files API & MCP Connector** | Stage 3 · 2025 | Pin | Builders had to maintain custom sandboxes, file pipelines, and MCP glue code. | Server-side code execution, native remote MCP connector, and Files API launched with Claude 4. | Shifted agent scaffolding burden from customer teams into Anthropic API. | Wave ③ | `[Observed]` |
| 10 | Sep 29, 2025 | **Claude Agent SDK** | Stage 3 · 2025 | **★ Hero** | Teams repeatedly rebuilt retry loops, context compaction, and safe tool harnesses. | Packaged the production agent harness behind Claude Code as a reusable developer SDK. | Unified engine powering **Claude Code**, **Cowork** (Jan '26), and **Duet** (Oct '26). | Wave ③ | `[Observed]` |
| 11 | Oct 16, 2025 | **Agent Skills** *(Open Std Dec '25)* | Stage 3 · 2025 | Pin | Teams kept re-prompting brand rules, SOPs, and domain workflows across tools. | Portable Markdown/workflow packages shared across Claude app, Code, and API. | Later integrated across **70+ external platforms** (Oct 22, 2026). | Wave ③ | `[Measured]` |
| 12 | Nov 18, 2025 | **Microsoft Foundry Integration** | Stage 3 · 2025 | Pin | Azure-committed enterprises faced procurement friction buying Claude separately. | Native availability inside Microsoft Foundry & Microsoft 365 Copilot (eligible for Azure commits). | Completed tri-cloud distribution alongside AWS Bedrock & Google Cloud. | Wave ③ | `[Observed]` |
| 13 | Dec 9, 2025 | **MCP Donated to Linux AAIF** | Stage 3 · 2025 | Pin | Single-vendor governance slowed universal cross-lab protocol adoption. | Donated MCP to the neutral **Agentic AI Foundation (AAIF)** under Linux Foundation (OpenAI co-founded). | Cemented neutral standard status; traded direct protocol control for gravity. | Wave ② | `[Observed]` |
| 14 | Apr 8, 2026 | **Claude Managed Agents** *(Beta)* | Stage 4 · 2026 H1 | **★ Hero** | Self-hosting agent sandboxes, queues, state, and memory slowed enterprise rollouts. | Hosted agent runtime & control plane; persistent **memory** added Apr 23, 2026. | Anchored enterprise platform expansion (55% Menlo / 58.1% Ramp share). | Wave ④ | `[Measured]` |
| 15 | Apr 16, 2026 | **Adaptive Thinking & `xhigh` Effort** | Stage 4 · 2026 H1 | Pin | Static reasoning settings forced suboptimal cost-vs-quality tradeoffs per request. | Adaptive thinking (Opus 4.6, Feb 5) + **`xhigh` effort level** (Opus 4.7, Apr 16) + 1M ctx beta. | Granular per-call latency, accuracy, and token-spend tuning. | Wave ④ | `[Observed]` |
| 16 | Jun 12–Jul 1, 2026 | **19-Day Export-Control Halt** *(Constraint)* | Stage 4 · 2026 H1 | Pin *(Crimson)* | Immediate US export controls forced global suspension of Fable 5 & Mythos 5. | Halted both models globally; restored Fable 5 Jul 1 with new classifier blocking >99% of targeted technique. | Highlighted regulatory dependency & benign-request false-positive tradeoff. | Wave ④ | `[Observed]` |
| 17 | Oct 22, 2026 | **Agent Skills → Linux AAIF** | Stage 5 · 2026 H2 | Pin | Enterprise teams wanted portable workflow definitions free of vendor lock-in. | Donated open **Agent Skills** specification to the Agentic AI Foundation. | **70+ platforms** integrated Skills at donation date. | Wave ③ | `[Measured]` |
| 18 | Nov 12, 2026 | **Self-Hosted Managed Agents** *(Priv. Beta)* | Stage 5 · 2026 H2 | Pin | Regulated firms pushed back against opaque vendor clouds for stateful agent execution. | Decoupled "brain" (harness) from "hands" (ephemeral sandboxes): run server, session DB, vault & workers in VPC/on-prem with ZDR & OpenTelemetry. | Answered enterprise perimeter & observability demands. *(Standalone pricing `[Unknown]`.)* | Wave ④ | `[Observed]` |
| 19 | Dec 15, 2026 | **Plugins API GA & Auto Model Router** *(Beta)* | Stage 5 · 2026 H2 | Pin | Governing enterprise plugins and manually selecting across 5 model tiers caused friction and waste. | **Plugins API GA**, Salesforce plugin GA, and **Auto Model Router beta** spanning the 80× price spread. | Closed the loop from manual API calls to policy-governed, auto-routed execution. | Wave ④ | `[Observed]` |

*(Note: 19 timeline milestones appear above when including both governance donations `MCP → AAIF` & `Skills → AAIF` and the `Jun 2026 Export-Control Halt` constraint, giving complete chronological coverage matching `index.html`.)*

---

## Part 3: Visual Insight Synthesis — Three Causal Theses for Agent PMs

1. **Model Capability Created the Overhang; Platform Primitives Turned It Into Enterprise Spend `[Inferred]`**  
   Every major revenue and adoption jump followed a *pair*: a foundation model leap plus a platform primitive that made it usable and affordable. `100K/200K` context needed **Prompt Caching (`-90%`)** to power long-running agents; `3.5 Sonnet` (`49% SWE / 14.9% OSWorld`) unlocked **Computer Use** and **MCP**; `Sonnet 4.5` (`61.4% OSWorld`) paired with the **Agent SDK** powered both **Claude Code** and **Cowork**.
2. **Open Standards at the Edges, Hosted & VPC Runtime at the Core `[Inferred]`**  
   Anthropic donated **MCP** (Dec 2025) and **Agent Skills** (Oct 2026) to the neutral Linux Foundation AAIF—trading direct protocol lock-in for ecosystem gravity (`10K+` MCP servers, `70+` Skills platforms). Meanwhile, it kept proprietary differentiation inside the **model weights**, the **shared Agent SDK harness**, and **Managed Agents** (expanding both to cloud hosting and **inside-the-perimeter self-hosted VPC** deployments).
3. **2.6× Release Cadence + 80× Price Spread Forced Routing Into the Platform Layer `[Inferred]`**  
   When models shipped once or twice a year with 2–3 tiers, developers could hardcode model strings. Once Anthropic shipped **13 distinct launches in 2026** spanning an **`80×` input price spread** (`Haiku 5.5 $0.10` → `Opus 5.5 $4` → `Fable 5.2 $8`), plus configurable `thinking` and `xhigh` effort knobs, manual model selection broke down—making the **Auto Model Router** (Dec 2026 beta) an architectural inevitability for agent unit economics.

---

## Known Data Conflicts & Epistemic Boundaries

- **Date conflicts (documented in Tracker):** `Opus 5.5` (Sep 22 Anthropic/Reuters vs Aug 31 New Runtime), `Fable 5.1` (Sep 1 release notes/Wiki vs Sep 15 newsroom index), `Claude 3.5 Sonnet` (Jun 20 Reuters/platform notes vs Jun 21 Anthropic page), `Prompt Caching` (Aug 14, 2024 launch; page header shows 2025 artifact, GA Dec 17, 2024).
- **Undisclosed metrics `[Unknown]`:** Standalone API vs. Claude Code revenue split after May 2026; retention/conversion rates for Agent SDK, Skills, or Managed Agents; standalone pricing for Self-Hosted Managed Agents; causal split between model quality gains and platform tooling gains.
- **Measurement caveats:** Menlo Ventures shifted from usage-based (mid-2025: 32%) to spend-based (end-2025: 40%, Nov 2026: 55%) enterprise share estimates; benchmark rankings are vendor-reported and vary across tests (e.g., Gemini 4 Carbon leads Fable 5.2 on AutomationBench `53.9%` vs `51.4%`).
