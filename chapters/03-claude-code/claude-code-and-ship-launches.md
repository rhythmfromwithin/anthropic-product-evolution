# Product Line 03 Audit: Claude Code & Claude Ship (Nov 2024 – Dec 2026)

> **Scope:** Complete workspace-verified launch chronology, ARR & packaging progression, guardrails, and coding agent competitive battleground for **Anthropic Product Line 03 (Claude Code & Claude Ship)**.
>
> **Epistemic Labels:** `[Observed]` direct product/pricing release or primary post · `[Measured]` disclosed run-rate, internal benchmark, or external survey · `[Inferred]` analytical linkage or competitive synthesis · `[Low Conf]` secondary aggregator / analyst estimate · `[Unknown]` undisclosed data boundary.

---

## 1. Claude Code & Claude Ship Chronology (Nov 2024 – Nov 2026)

| Date | Phase | Milestone | Type | Key Detail & Metrics | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sep 2024 | Phase 0 | Boris Cherny Joins Anthropic | Origin | Leads internal agentic coding experimentation in terminal. | `[Observed]` |
| Nov 2024 | Phase 0 | Internal Terminal Prototype | Prototype | Built in terminal as cheapest surface to *"feel the model as raw as possible."* Hit **20% eng adoption Day 1, 50% by Day 5** (`Pragmatic Engineer`, `Platformer`). | `[Measured]` |
| **Feb 24, 2025** | **Phase 1** | **★ Claude Code Research Preview** | **Hero Launch** | Invite-only npm CLI (Node 18+), metered at **Claude 3.7 Sonnet** API rates (`$3/$15` per 1M tokens). Shipped **same day as 3.7 Sonnet** (hybrid reasoning). Early limits: API cost unpredictability & manual approval fatigue (`DevClass`). | `[Observed]` |
| Apr 9, 2025 | Phase 2 | Claude Max (`$100` / `$200`) | Packaging | `$100/mo` (5× Pro) and `$200/mo` (20× Pro). Eliminated metered API billing shock for heavy Claude Code users; matched ChatGPT Pro (`$200`, Dec '24). | `[Observed]` |
| May 22, 2025 | Phase 2 | Claude Code GA + Opus 4 / Sonnet 4 | GA + Model | Paired with **Opus 4 & Sonnet 4** (`72.7%` SWE-bench Verified). Added VS Code/JetBrains integrations, GitHub Actions, and early SDK (`agg` detail for IDE/Actions). | `[Observed]` |
| Jun 4, 2025 | Phase 2 | Included in `$20` Pro Plan | Funnel | Added Claude Code (shorter session limits) to `$20/mo` Pro — widened individual developer adoption funnel. | `[Observed]` |
| Jul 28 / Aug 28, 2025 | Phase 2 | Weekly Usage Caps | Guardrail | Layered weekly caps atop 5-hour rolling limits to curb 24/7 background abuse, account sharing, and resale. Anthropic stated **`<5%`** of subscribers affected. | `[Observed]` |
| Aug 20, 2025 | Phase 2 | Team & Enterprise Premium Seats | Enterprise | Centralized admin analytics, spend limits, managed settings, and **Compliance API**. Formal transition from individual tool to corporate procurement. | `[Observed]` |
| Sep 2, 2025 | Phase 2 | `>$500M` Run-Rate | Scale | Passed **`>$500M`** annualized run-rate; usage grew **`>10×` in 3 months** (Series F disclosure). | `[Measured]` |
| **Sep 29, 2025** | **Phase 3** | **★ Checkpoints, Subagents, Hooks & Native VS Code Ext** | **Hero Harness** | Shipped alongside **Sonnet 4.5** (`77.2%` SWE-bench Verified, `61.4%` OSWorld) and **Claude Agent SDK**. Added background tasks & rewindable checkpoints. | `[Observed]` |
| Oct 9, 2025 | Phase 3 | Claude Code Plugins (Public Beta) | Ecosystem | Shareable plugin setups across teams and developer community. | `[Observed]` |
| **Oct 20, 2025** | **Phase 3** | **★ Sandboxed Bash + Claude Code on the Web** | **Hero Trust** | Isolated OS/cloud sandboxes. Internal telemetry: users previously approved **`~93%`** of permission prompts manually; sandboxing cut prompts by **`-84%`**. | `[Measured]` |
| Nov 24, 2025 | Phase 3 | Opus 4.5 Reset (`$5/$25`) | Model Unlock | `-67%` price reset vs. Opus 4/4.1 (`$15/$75`) and **`76%` fewer output tokens** at matched SWE-bench score — dramatically improved agent loop economics. | `[Observed]` |
| Dec 2, 2025 | Phase 3 | `$1B` Run-Rate + Bun Acquisition | Scale + M&A | Reached **`$1B`** annualized run-rate; Anthropic **acquired Bun** to vertically integrate the JS runtime powering Claude Code. | `[Measured]` |
| Feb 12, 2026 | Phase 4 | `>$2.5B` Run-Rate | Scale | **`>2×` since Jan 1, 2026**; **`>50%` enterprise**; business subscriptions **`4×`**; weekly active users **`2×`** in the first 6 weeks of 2026. | `[Measured]` |
| Feb 20, 2026 | Phase 4 | Claude Code Security | Security | Automated vulnerability scanning + patch proposals inside repositories. | `[Observed]` |
| May 2026 | Phase 4 | Secondary Estimate: `~$8B` CC ARR | Analyst Est. | Sacra secondary estimate — treat strictly as directional upper-bound context, not primary disclosure. **No public CC ARR disclosed after May 2026.** | `[Low Conf]` |
| May 28, 2026 | Phase 4 | Dynamic Multi-Agent Workflows (`agg`) | Scale | Up to **16 concurrent agents** executing coordinated repository workflows. | `[Low Conf]` |
| Sep 14, 2026 | Phase 4 | Weekly Limit Adjustment (`agg`) | Guardrail | Weekly limits permanently set **`+25%`** above pre-promotion levels (`-17%` vs. promo). | `[Low Conf]` |
| Oct 15, 2026 | Phase 4 | Hosted GitHub PR Review GA (`agg`) | Workflow | Team/Ent hosted PR review, Projects beta, `AGENTS.md` fallback, auto-compaction near 400K tokens. | `[Low Conf]` |
| **Nov 23, 2026** | **Phase 4** | **★ Claude Ship (Beta)** | **Hero SDLC** | Bundles **Code Review, PR Steward & Approvals** on GitHub for Team/Enterprise — directly attacking the post-coding merge bottleneck created by agentic velocity. | `[Observed]` |

> **Cross-Line Note (Non-Double-Counted):** **Claude Tag (`@Claude` in Slack, Jun 23, 2026)** lives in **Product Line 04 (Workplace)** rather than PL03, but wrote **65%** of Anthropic's internal product-team code — demonstrating cross-line compounding between Workplace triggers and Claude Code harnesses.

---

## 2. ARR Disclosures & Data-Visibility Boundary

| Date | Reported CC Run-Rate | Source / Basis | Key Driver / Context | Epistemic Status |
| :--- | :--- | :--- | :--- | :--- |
| Feb 24, 2025 | `$0` (Launch) | Research preview | Metered API (`$3/$15` 3.7 Sonnet) | `[Observed]` |
| Sep 2, 2025 | `>$500M` | Anthropic Series F post | Max (`$100/$200`), GA, Pro (`$20`), `>10×` usage in 3 mo | `[Measured]` |
| Dec 2, 2025 | `$1.0B` | Anthropic disclosure | Checkpoints/SDK, Sandbox (`-84%`), Opus 4.5 (`$5`), Bun acq | `[Measured]` |
| Feb 12, 2026 | `>$2.5B` | Anthropic disclosure | `>50%` Enterprise, business subs `4×`, WAU `2×` in 6 wks | `[Measured]` |
| May 2026 | `~$8.0B` | Sacra secondary estimate | Unconfirmed secondary modeling — not primary Anthropic filing | `[Low Conf]` |
| Jun–Dec 2026 | **Undisclosed** | No public CC-specific ARR | Explicit reporting boundary — avoid extrapolating | `[Unknown]` |

**Explicitly `[Unknown]` in Workspace:**
- Cohort retention, DAU/WAU stickiness, and seat expansion rates for Claude Code.
- Activation rates from `$20` Pro → `$100/$200` Max → Team/Enterprise Premium seats.
- Causal split between **foundation model gains** (`3.7 → 4 → 4.5 → 5.5`) vs. **harness/product engineering** (`Checkpoints`, `Sandbox`, `Bun`, `Ship`).
- Post-May 2026 standalone Claude Code ARR.

---

## 3. Coding Agent Competitor Landscape (2023 – Dec 2026)

| Player | Starting Surface & Scale | Turning-Point Reactions (2025) | Late-2026 Architecture & Distribution | Strategic Pressure / Pivot |
| :--- | :--- | :--- | :--- | :--- |
| **Anthropic (Claude Code & Ship)** | Terminal CLI (`Feb 24, '25`) · Zero IDE rebuild | Max (`Apr`), GA+IDE (`May`), Ent Seats (`Aug`), Checkpoints/SDK (`Sep`), Sandbox `-84%` (`Oct`), Bun (`Dec`) | Multi-surface: CLI + Native VS Code/JetBrains + Web + **Claude Ship** (GitHub PR Review, Steward & Approvals) | Leads autonomy & SO '26 (`65.5%`); exposed to GitHub bundling & PR review bottleneck. |
| **GitHub Copilot (Microsoft)** | IDE Incumbent (`2021–24`, `$300M` '24 run-rate, **15M devs** May '25) | **Feb 24, '25:** VS Code Agent Mode + MCP *(exact same day as CC)*. **May 19, '25:** Copilot Coding Agent (`+2.8 mo`). | **Oct 28, '26 (Universe):** Copilot Projects (multi-repo cloud fleets) + Agent Host Protocol + **Copilot Fusion** router *(within 2 pts of Opus 5.5 Max at **50% cost / 40% less time**)* + bundled in GitHub Enterprise at no extra seat fee. | Highest enterprise bundling & routing-layer squeeze on standalone Claude Code margins. |
| **Cursor (Anysphere → SpaceX)** | AI-Native IDE fork (`Mar '23`) · `>$100M` Jan '25 → **`>$500M` ARR** May '25 (`$9.9B` val Jun '25) | May–Jun '25: Background agents, Slack, `$200` plan. **Oct 29, '25:** Cursor 2.0 + proprietary **Composer** model. | **Jun 16 / Aug 14, '26:** Acquired by **SpaceX for `$60B`**. **Sep–Nov '26 wave:** Self-hosted cloud agents (`Sep 2`), Projects (`Sep 10`), Rollouts & Security bots (`Sep 23`), **Agent SDK** (`Oct 20`), **Multiplayer Projects** (`Nov 10`). | Multi-agent IDE velocity + proprietary model stack + SpaceX capital backing. |
| **OpenAI Codex** | Apache 2.0 CLI (`Apr 16, '25`, `+1.7 mo` after CC) | **May 16, '25:** Codex Cloud preview — lacked PMF by summer '25 (`Every`) → **pivoted back to local CLI/IDE**. | **Sep 29, '26:** **GPT-6 Astra Ultrafast** (`300 tok/s`, **8× faster** in Codex). **Nov 17, '26:** GPT-6.2 Astra & Sol in Codex. | Speed differentiation (`300 tok/s`) & shared `$24B / $34B` coding market duopoly with Claude Code. |
| **Google (Gemini CLI → Antigravity)** | Open-source CLI (`Jun 25, '25`, `+4.0 mo` after CC; free `60 req/min`, `1,000/day`) | Jul '25: Windsurf `$2.4B` CEO licensing deal after OpenAI `~$3B` bid collapsed. | **2026:** Gemini CLI **retired / replaced by Antigravity CLI** (`16.0%` SO '26). | Free-tier reset wedge; brand/tool churn (`Gemini CLI → Antigravity`) slowed share. |

**Additional Consolidation Context:**
- **Devin** (Mar '24) & **Copilot Workspace** (Apr '24) pioneered early async coding prototypes; **Cline** established the open-source VS Code baseline.
- **Windsurf (Jul '25):** OpenAI `~$3B` acquisition collapsed → Google struck `$2.4B` CEO licensing deal → Cognition acquired remainder.

---

## 4. Adoption & Market-Share Benchmarks (with Caveats)

### A. Stack Overflow Developer Surveys
| Tool | SO 2025 *(AI agent users, n=8,323)* | SO 2026 *(coding agents)* | Direction / Caveat |
| :--- | :---: | :---: | :--- |
| **Claude Code** | `40.8%` | **`65.5%`** | `#1` in 2026 *(2025 vs. 2026 denominators & wording differ — directional only)* |
| **GitHub Copilot** | `67.9%` | `58.7%` | `#2` in 2026 *(incumbent base remains huge)* |
| **OpenAI Codex** | — | `29.5%` | CLI Apr '25 → rapid rebound post-Cloud pivot |
| **Cursor** | — | `25.5%` | Acquired by SpaceX `$60B` |
| **Google Antigravity** | — | `16.0%` | Replaced Gemini CLI |

### B. JetBrains Survey (`May–Jul 2026`, Aggregator `[Low Conf]`)
- **Claude Code:** `39%` used at work vs. **GitHub Copilot:** `21%` used at work.

### C. Menlo Ventures Coding Spend & Market Concentration `[Measured]`
- **Enterprise Coding AI Spend (2025):** `$4.0B`
  - **Anthropic coding share:** `42%` (Mid-2025) → **`54%`** (End-2025)
  - **OpenAI coding share:** `21%` (Mid-2025) → `21%` (End-2025)
- **2026 Coding Market (Menlo estimate):** **`$34.0B` total**
  - **Claude Code + OpenAI Codex combined:** **`$24.0B` of `$34.0B` (`70.6%`)** — extreme duopoly concentration at the coding-agent layer.
