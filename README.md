<p align="center">
  <a href="https://infinitytechstack.uk">
    <img src="./assets/optical-header.svg" alt="Bart Chmiel (@ModernOps888): Enterprise &amp; Sovereign AI Architect, Bare-Metal Rust &amp; CUDA" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://infinitytechstack.uk"><code>infinitytechstack.uk</code></a>
  &nbsp;&middot;&nbsp;
  <a href="https://infinitytechstack.uk/projects"><code>Projects Hub</code></a>
  &nbsp;&middot;&nbsp;
  <a href="https://infinitytechstack.uk/consulting"><code>About &amp; Consulting</code></a>
  &nbsp;&middot;&nbsp;
  <a href="https://infinitytechstack.uk/rss.xml"><code>RSS Feed</code></a>
  &nbsp;&middot;&nbsp;
  <a href="https://zenodo.org/records/25099292"><code>Zenodo Preprint v5 (8B)</code></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/infinitytechstack/"><code>LinkedIn</code></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:bart@infinitytechstack.uk"><code>bart@infinitytechstack.uk</code></a>
</p>

---

### `01 // OPEN-SOURCE SYSTEMS & INFRASTRUCTURE`

Independent systems engineering focused on consumer-GPU LLM runtimes (`8 GB VRAM`), deterministic MCP/epistemic guardrails, self-hosting compilers, and self-hosted Rust infrastructure. Figures are author-reported. See each repository for methods and known limitations.

| System | Release & Stack | Verified Scope & Telemetry | Live Showcase |
| :--- | :--- | :--- | :--- |
| **[HARNESS](https://github.com/ModernOps888/harness)** | `v1.0.0` &middot; Rust, wgpu, CUDA, TS | Local 30B-32B coding agent engine & native VS Code Chat Provider on 8 GB VRAM (`83` tests: 72 Rust + 11 ext): `21.40 tok/s` 30B MoE decode, `446.86 tok/s` 32K prefill, `14/16` hidden SWE-Lite, `12/12` on a 12-task HumanEval+ subset, `24/24` Trench compiler gate, 11 Rust/wgpu crates. | [infinitytechstack.uk/harness](https://infinitytechstack.uk/harness) |
| **[MCPlex](https://github.com/ModernOps888/mcplex)** | `v0.8.1` &middot; Rust, Tokio, Axum | Security-first MCP smart gateway (`44/44` Rust tests): tool routing (keyword by default, optional n-gram hashing), constant-time dynamic-reload auth, role-based access control, strict loopback CORS, and `15`-key redacted audit logs. | [infinitytechstack.uk/mcplex](https://infinitytechstack.uk/mcplex) |
| **[ChronoFact](https://github.com/ModernOps888/chronofact)** | `v1.5.1` &middot; Rust, SQLite WAL, React | Epistemic AI backbone & MCP server (`140/140` Rust tests): `<5 ms` training-cutoff drift detection (Dec 2026 horizon), `74-92%` TF-IDF schema pruning, `0.72` memory gating, and HMAC-SHA256 attestations. | [infinitytechstack.uk/chronofact](https://infinitytechstack.uk/chronofact) |
| **[Project SPINE](https://github.com/ModernOps888/spine)** | `v1.5.1` &middot; Rust, Axum, React HUD | 33-vertebrae anti-sycophancy firewall (`67/67` Rust tests): `<0.2 us` Aho-Corasick scanning, two-phase streaming sanitizer, full `/v1/completions` audit, CoT ReasoningDemuxer, and `100%` KV prefix cache retention. | [infinitytechstack.uk/spine](https://infinitytechstack.uk/spine) |
| **[Vitalis](https://github.com/ModernOps888/vitalis)** | `v1333.1.1` &middot; Rust, Cranelift JIT/AOT | Self-hosting compiled language built from scratch (`450` modules, `7,424` passing tests, `1,723+` builtins): Hindley-Milner type inference, algebraic effects, SIMD, and x86_64 / ARM64 / RISC-V codegen. | [infinitytechstack.uk/vitalis-v1333](https://infinitytechstack.uk/vitalis-v1333) |
| **[PulseBridge](https://github.com/ModernOps888/pulsebridge)** | `v2.1.1` &middot; Rust, Win32 GDI, React | Remote mobile companion & MCP telemetry bridge for Antigravity, Cursor, and VS Code: `150 ms` GDI frame cache, strict URL/RBAC/WS SecOps, multi-IDE workspace discovery, and zero-trust Bearer/PIN auth. | [infinitytechstack.uk/pulsebridge](https://infinitytechstack.uk/pulsebridge) |
| **[Infinity Security Stack](https://github.com/ModernOps888/infinity-Security-stack)** | `v0.2.0` &middot; Apache-2.0 Rust | Four self-hostable Rust services replacing proprietary SaaS (`158` Rust tests across 4 crates): **Infinity ID** (OIDC/MFA/RBAC), **Observe** (logs/traces), **Data** (HNSW vector/analytics), and **Stream** (commit log/BM25). | [infinitytechstack.uk/infinity-security](https://infinitytechstack.uk/infinity-security) |
| **[Custodian Seal](https://github.com/ModernOps888/custodian-seal)** | Rust | Standalone code verification control plane: polyglot sleeper-bug autopoisoning, hermetic sandboxes, Ed25519 certificates, an MCP server, and a local verification cockpit. | [infinitytechstack.uk/custodian-seal](https://infinitytechstack.uk/custodian-seal) |
| **[The Forge](https://github.com/ModernOps888/the-forge)** | `v2.6.1` &middot; Python, Vitalis JIT | Multi-agent code evolution arena (`13/13` pytest): competing Dec 2026 LLMs evolve candidates under Vitalis JIT / isolated `.sl` verification, `18`-type Factory (`9` languages + Lean 4 proofs), KLS trajectory pruning, and AST/shell governance. | [infinitytechstack.uk/the-forge](https://infinitytechstack.uk/the-forge) |
| **[AgentLens](https://github.com/ModernOps888/agentlens)** | `v1.4.1` &middot; TypeScript, Next.js, MCP | Developer inspector for multi-agent workflows (`5/5` core tests): session timeline stepping, per-model Dec 2026 token/cost telemetry, heuristic anomaly detection, Python/Node SDKs, MCP server, and VS Code extension. | [infinitytechstack.uk/agentlens](https://infinitytechstack.uk/agentlens) |
| **[Humaniser](https://github.com/ModernOps888/humaniser)** | `v2.6.1` &middot; JS/TS, Zero-Dep | Deterministic 9-stage client-side text humanisation pipeline (`33/33` regression tests): strips zero-width / `U+202F` artifacts and AI tropes while preserving APA/IEEE citations, LaTeX math, and code blocks. | [infinitytechstack.uk/humaniser](https://infinitytechstack.uk/humaniser) |
| **[Infinity Signal](https://github.com/ModernOps888/infinity-signal)** | `v2.2.0` &middot; TypeScript, Next.js | Read-only educational market dashboard (not financial advice) computing `20` technical indicators across `37` instruments and `7` timeframes with regime-weighted scoring and Sharpe/Wilson CI backtesting. | [infinitytechstack.uk/infinity-signal](https://infinitytechstack.uk/infinity-signal) |
| **[Gestalt Blueprint](https://github.com/ModernOps888/gestalt-blueprint)** | `v1.0.1` &middot; Python, FastAPI, Ollama | Cognitive topology & Socratic blueprint extractor (`37/37` pytest): resolves architectural forks, generates template-based starter code and documents, and gives a rough VRAM estimate from the parameter count in a model's name. | [infinitytechstack.uk/gestalt](https://infinitytechstack.uk/gestalt) |

<br />

<p align="center">
  <img src="./assets/architecture-map.svg" alt="Infinity Tech Stack 3-Layer Systems Architecture" width="100%" />
</p>

---

### `02 // PUBLISHED RESEARCH & PRIVATE ENGINE SHOWCASES`

#### Neuromantix Cortex v5.0-H31 (8B) &middot; [Zenodo Preprint v5 (`10.5281/zenodo.25099292`)](https://zenodo.org/records/25099292) &middot; [Live Showcase](https://infinitytechstack.uk/axiom)

Full-scale 8B verification of a constant-state `3:1` hybrid architecture (`27` QK-Norm SWA-3072 + `9` Gated DeltaNet layers) with modular `2:4` sparse experts, biologically gated wake/sleep consolidation, and static CUDA-Graph serving on a single `8 GB` NVIDIA RTX 5060 (derived exclusively from Apache-2.0 open weights; proprietary source, custom kernels, and trained weights remain private).

| Verification Dimension | Cortex v5.0-H31 (8B) | Dense Qwen3-8B Baseline | Delta / Verified Scope |
| :--- | :--- | :--- | :--- |
| **32K Context State (BF16)** | `343.05 MiB` constant `O(1)` | `4,608.00 MiB` linear KV | **`13.43x` state compression** |
| **Broad-800 Depth (4-Way Live Neurogenesis)** | **`69.62%`** (`5.782 GB` VRAM) | `64.62%` | **`+5.00 pts`** (`0/220` routing hijacks) |
| **Math & Code (Auto-Routed, Unseen; GSM8K-80, MBPP-80, HumanEval-60 subsets, 4-bit NF4)** | `65.00%` GSM8K &middot; `63.75%` MBPP &middot; `75.00%` HumanEval | `57.50%` &middot; `26.25%` &middot; `75.00%` | `+7.50 pts` GSM8K &middot; **`2.43x` MBPP** &middot; `78.33%` local INT8 `lm_head` |
| **RTX 5060 Flat 8K Decode & Energy** | **`66.37 -> 58.56 tok/s`** (`2.280 J/tok`) | `11.0 -> 11.25 tok/s` (`6.943 J/tok`) | **`5.21x-6.15x` faster** &middot; **`3.05x` lower energy** (`5.129 GB` VRAM) |
| **Wake/Sleep & Zero-Backprop 8B ES** | `+4.404 nats` (`0.000` drift) &middot; `0.00 GB` autograd | Standard static weights | `5/5` fact discrimination &middot; `2/2` flips &middot; ES inside `5.556 GB` VRAM |

- **Author-Run Benchmark Records:** [neuromantix-arc-agi-3](https://github.com/ModernOps888/neuromantix-arc-agi-3) (`22/25` public ARC-AGI-3 games; not an ARC Prize leaderboard entry) &middot; [neuromantix-livebench](https://github.com/ModernOps888/neuromantix-livebench) (`97.0%` on 3 reasoning tasks, `100%` on 1 data analysis task, `81%` on 1 math task; not a livebench.ai entry). Neither has been independently verified.
- **Additional Architecture Showcases:** [VOID 4.0](https://infinitytechstack.uk/void) (`7.6B` MD-VPO RLVR code/math engine, `27/30` subset at `67-74` raw / `33` TTC tok/s, `5/12` custom SWE parity w/ 1-shot 30.5B in `4.36 GiB` VRAM) &middot; [Freedom OS](https://infinitytechstack.uk/freedom) (`30`-module zero-dependency bare-metal x86_64 Rust OS kernel) &middot; [OSS Alternatives](https://infinitytechstack.uk/alternatives) (`27` factual SaaS comparisons)

---

### `03 // FREE ENGINEERING PLATFORM (INFINITYTECHSTACK.UK)`

Everything below runs **100% free with zero sign-up** and client-local progress (`310` lessons &middot; `309` interactive browser CLI labs &middot; `677` quizzes).

| 8 Free Browser Developer Tools | 9 Full Interactive Academies + 4 Vendor Field Guides |
| :--- | :--- |
| **[Humaniser AI](https://infinitytechstack.uk/humaniser)**: 9-stage deterministic AI text humaniser, 603 rules, citation shield | **[Zero to Hero](https://infinitytechstack.uk/zero-to-hero)**: 14-day beginner AI coding on-ramp |
| **[Prompt Studio](https://infinitytechstack.uk/prompt-playground)**: 75-model prompt compiler (14 vendors) & MCP `2026-07-28` schemas | **[MCP Academy](https://infinitytechstack.uk/mcp)**: `2026-07-28` spec, SEP-2127, OAuth 2.1 & gateways |
| **[EU AI Act & UK Law Hub](https://infinitytechstack.uk/eu-ai-act)**: Omnibus `(EU) 2026/1744`, UK DUAA 2025 & [8 sector guides](https://infinitytechstack.uk/eu-ai-act/fintech-banking) | **[Cursor Academy](https://infinitytechstack.uk/cursor-academy)**: Composer, Agent SDK, `.mdc` rules & hooks |
| **[Forge SEO](https://infinitytechstack.uk/forge-seo)**: 10-bot AI search crawler auditor, `/llms.txt` & JSON-LD `@graph` builder | **[Open Source AI Academy](https://infinitytechstack.uk/opensource-academy)**: llama.cpp, vLLM, quantization & local VRAM |
| **[CostForge FinOps](https://infinitytechstack.uk/api-calculator)**: Dec 2026 LLM pricing, cache TTL & [8 GPU breakeven guides](https://infinitytechstack.uk/api-calculator/self-hosted-8b-rtx-5060-vs-frontier-apis) | **[AWS Bedrock Academy](https://infinitytechstack.uk/bedrock-academy)**: AgentCore V2, Converse API, Guardrails & FinOps |
| **[Claude Toolkit](https://infinitytechstack.uk/claude-toolkit)**: Hardened `CLAUDE.md`, hooks & client-side MCP security linter | **[Inference & Harness Academy](https://infinitytechstack.uk/harness-academy)**: Rust runtimes, KV-cache & CUDA 13.5 |
| **[ResumeForge v4.0](https://infinitytechstack.uk/resume-builder)**: 100-point ATS CV builder, multi-page A4/Letter preview & 33 role guides | **[Rust Systems & AI Academy](https://infinitytechstack.uk/rust-academy)**: Rust 1.100, Cranelift JIT, SIMD & CUDA PTX |
| **[PropValuer Pro](https://infinitytechstack.uk/propvaluer)**: Free unlimited UK property valuation, HM Land Registry comps, SDLT & A4 PDF | **[Agents Academy](https://infinitytechstack.uk/agents-academy)** &middot; **[Claude Academy](https://infinitytechstack.uk/claude-academy)** &middot; Field Guides: [OpenAI](https://infinitytechstack.uk/openai-academy) / [Vertex AI](https://infinitytechstack.uk/vertex-academy) / [Foundry](https://infinitytechstack.uk/azure-foundry) / [Copilot](https://infinitytechstack.uk/copilot-academy) |

---

### `04 // ENTERPRISE & SOVEREIGN AI ARCHITECTURE`

- **Sovereign & Multi-Cloud AI Estates:** Private self-hosted open-weight estates alongside Azure AI Foundry, AWS Bedrock, Entra ID, and Zero Trust enterprise data boundaries (`14+` years production experience).
- **Agentic Orchestration & MCP Security:** Production MCP servers, RBAC tool sandboxing, semantic routing, deterministic runtime guardrails, and EU AI Act / UK DUAA governance.
- **Open-Model Validation & Latency Engineering:** Dense & MoE architectures, quantization (`GGUF`, `AWQ`, `FP8`, `NF4`), compiler-gated eval harnesses, VRAM sizing, and bare-metal `Rust` / `CUDA` / `wgpu` / `vLLM` optimization.
- **Core Stack:** `Rust` &middot; `CUDA / Triton / wgpu` &middot; `Python` &middot; `TypeScript / Next.js / React 19` &middot; `C++20` &middot; `Cranelift JIT` &middot; `MCP` &middot; `Azure AI Foundry` &middot; `AWS Bedrock` &middot; `Entra ID / Zero Trust` &middot; `Docker / Linux`

<p align="center">
  <sub>
    <a href="https://infinitytechstack.uk">infinitytechstack.uk</a> &middot;
    <a href="https://infinitytechstack.uk/consulting">About &amp; Systems Portfolio</a> &middot;
    <a href="https://infinitytechstack.uk/llms.txt">llms.txt</a> &middot;
    London, UK
  </sub>
</p>
