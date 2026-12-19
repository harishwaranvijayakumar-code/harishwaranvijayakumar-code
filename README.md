# Harishwaran Vijayakumar

**0→1 Distributed Systems & AI-Agent Infra.**

I build against the hair-on-fire bugs that break prod when traffic spikes or LLMs get tools: runaway token burn, silent state drift, `p99` tail stalls, leaked customer PII, and unverified mutations. **20 shipped repos** (**19 live URLs**) — every core mechanism is wrapped in atomic invariants, backed by a fault-injection harness, and shipped with receipts.

[Portfolio](https://harishwaranv.github.io) · [LinkedIn](https://www.linkedin.com/in/harishwaran-vijayakumar) · [Email](mailto:harishwaranvijayakumar33@gmail.com)

---

### Why 11 Repos Share the Plumbing

Most student portfolios drown in half-finished clones. I took the opposite bet: **reuse the boring plumbing on purpose** so every build isolates one hard systems invariant instead of burning weeks on boilerplate.

* **11 TypeScript + Redis Lua proxies** — 5 **Hono** data-plane proxies (`Spillway`, `Overtake`, `Meridian`, `Sluice`, `Tally`) + 6 **Nest.js / Express** control-and-wire proxies (`Stopcock`, `Vouch`, `Cloak`, `Cinch`, `Readloom`, `Splice`). Same Next.js 15 live SSE control deck, same atomic Lua + `memory-fallback` engine — fast loop from idea → chaos test → live URL.
* **5 Python / Django backends** — real PostgreSQL, OpenSearch, Jaeger Query, GitHub webhooks, and lease-backed workers (`IndexForge`, `Causality`, `LedgerFlow`, `FlowPilot`, `Saffron`).
* **4 ecosystem / hackathon builds** — zero-egress Atlassian Forge (`Tether`), cross-site `postMessage` RPC (`Handoff`), deterministic `BigInt` pricing firewall (`Hardline`), and `0:00–0:25` utility timing scrubber (`Tell`)[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span).

---

### Start Here *(Recommended 6 Pins)*

| Repo | Hair-on-Fire Problem | How It's Solved | Receipts vs. Baseline |
| :--- | :--- | :--- | :--- |
| [**Spillway**](https://spillway.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/spillway) | Non-critical traffic starves checkout during spikes | Nested priority shedding (`100/85/65%`) + `500 ms` `p95` AIMD + Redis Lua slots | `CRITICAL` completed `115 → 1,128` (`9.8×`); `p95` `472 → 156 ms` (`−67%`); `99%` background shed (`48` workers, `18`-conn pool) |
| [**Overtake**](https://overtake-h3ub.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/overtake) | One slow replica tanks `p99` under fan-out | Speculative hedged requests + `AbortController` cancel + Lua millitoken cap (`15%`) | `p99` `457 → 128 ms` (`−72%`); `p95` `−85%`; `159/166` hedge wins at `5.3%` extra load (`5%` `420 ms` GC stalls) |
| [**Meridian**](https://meridian-w4en.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/meridian) | Scaling stampedes & viral hot-keys melt one shard | `32`-vnode `MurmurHash3` ring + atomic Lua `(1 + ε)` clockwise spillover | `p99` `504 → 76 ms` (`−85%`); skew `3.18× → 1.14×`; `19.5%` vs. `80.0%` `Modulo-N` churn (`4 → 5` shards) |
| [**Stopcock**](https://stopcock.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/stopcock) | Agent retry loops burn cash & run injected tools | Canonical `SHA-256` loop breaker + capability firewall + atomic micro-USD Lua valve | `144/144` hazards blocked (`0` leaked); `48 → 0` spend overruns; `972,960` tokens (`$4.8648`) saved; `p99` `−74.1%` |
| [**IndexForge**](https://indexforge-awp2.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/indexforge) | Dual-writes silently desync DB & search index | Transactional outbox + claim-token fencing + atomic OpenSearch alias swap + SSRF-pinned crawler | PG 17 ↔ OpenSearch 3.9 · `183` reqs · `0.00%` err · `p50` `31 ms` · `p95` `63 ms` (local `5`-worker run) · live CI |
| [**Causality**](https://causality-x0qi.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/causality) | Slow leaf spans disguise themselves as ancestor bugs | Differential DAG span aggregation + descendant regression discounting | `114` passing tests · Jaeger Query ingestion (`≤ 1 MiB` JSON) · flags parent symptoms deterministically |

**Hackathon Ships Outside the Comfort Zone**
* [**Tether**](https://github.com/harishwaranvijayakumar-code/tether) — Zero-egress Atlassian Forge (`nodejs24.x`) app sealing Confluence spec terms to Jira sign-offs with `SHA-256`, `rovo:agent`, and `rovo:mcp`. Typo-immune; auto-blocks launch gates on material drift. *(Codegeist 2026)*
* [**Handoff**](https://harishwaranvijayakumar-code.github.io/handoff/) — Browser-native Open Agentic Web (`MVP Profile 0.3`) itinerary domino re-router bridging 5 peer sites over `postMessage` RPC with an explicit approval gate. *(Open Agentic Web Challenge)*
* [**Hardline**](https://hardline-web.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/hardline) — Seller-side deterministic `BigInt` pricing firewall, HMAC KYA gate, and SHA-256 audit ledger. `0` floor violations across `1,000` runs (`7,688` solves/sec; `9/9` passing tests). *(Zyrelyx Global AI Hackathon)*[span_2](start_span)[span_2](end_span)
* [**Tell**](https://harishwaranvijayakumar-code.github.io/tell/) · [Code](https://github.com/harishwaranvijayakumar-code/tell) — Deterministic opening-round (`0:00–0:25`) utility timing scrubber, orbital dial, and 3-line counter-call cue card with live JSON validation (`12/12` passing tests). *(Cloud9 x JetBrains: Sky's The Limit Hackathon 2026)*[span_3](start_span)[span_3](end_span)

---

### One Footgun, Three Trade-Offs

Dual-writes and ambiguous timeouts bite every backend team. I built the same core failure surface three different ways to feel the real trade-offs:

| Build | Failure Surface | Mechanism | Honest Trade-Off |
| :--- | :--- | :--- | :--- |
| **IndexForge** | PG ↔ OpenSearch silent drift | Same-TX `OutboxEvent` + claim lease + atomic alias swap | Eventual search visibility traded for zero lost indexing intent |
| **LedgerFlow** | Ambiguous payment timeouts & crashes | Unique idempotency fingerprint + `UNKNOWN` attempt state + DB lease | Full reconciliation traceability; simulated processor, inline demo worker |
| **Tally** | Compound crashes, drops, replays & zombies | ACID outbox + Redis Lua monotonic fence + decorrelated-jitter DLQ | `O(1)` edge deflection (`$0` drift vs. `−$250` naive); depends on atomic Lua gate |

---

### All 20 Shipped Repos

**I. Infra, Tail Latency & State Correctness**
* **Spillway** · Adaptive AIMD priority load shedder ([Live](https://spillway.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/spillway))
* **Overtake** · Speculative hedged request router ([Live](https://overtake-h3ub.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/overtake))
* **Meridian** · Bounded-load consistent hashing router ([Live](https://meridian-w4en.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/meridian))
* **Sluice** · Event-time watermark & Lua window retraction engine ([Live](https://sluice-pg6d.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/sluice)) — `100.0%` vs. `81.0%` completeness (`+3.4 s` jitter); `97.5%` vs. `78.8%` (`+6.5 s` stragglers)
* **Tally** · Outbox relay, monotonic fencing & DLQ clearinghouse ([Live](https://tally-f1je.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/tally)) — `$0` vs. `−$250` drift (`200` `$50` transfers); `105` replays/zombies deflected; `p99` `73 → 42 ms`
* **Readloom** · Read-Your-Own-Writes LSN consistency proxy ([Live](https://readloom-dyed.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/readloom)) — `0/360` stale reads (`7.50% → 0.00%`) at `91.67%` replica offload
* **IndexForge** · Search-index sync service & SSRF-hardened crawler ([Live](https://indexforge-awp2.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/indexforge))

**II. AI-Agent Guardrails & Token Unit Economics**
* **Stopcock** · Loop circuit-breaker, capability firewall & spend valve ([Live](https://stopcock.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/stopcock))
* **Vouch** · Span-attributed RAG grounding proxy, zero LLM-judge overhead ([Live](https://vouch-h3ur.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/vouch)) — `340/340` unverified claims quarantined (`0.00%` leak), `380/380` valid recall, `p99` `−55.9%`
* **Cloak** · Reversible PII/secret vault & prompt-injection scrubber ([Live](https://cloak-3yp2.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/cloak)) — `960/960` spans sealed, `240/240` injections stripped, `480/480` lossless restores, `p99` `−57.7%`
* **Cinch** · Pin-preserving context compactor & Lua headroom gate ([Live](https://cinch-oqhz.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/cinch)) — `−87.95%` token footprint, `0/360` overflows, `4,680/4,680` invariants kept (vs. `81.54%` FIFO)
* **Splice** · Copy-on-write `SHA-256` trajectory debugger & replay store ([Live](https://splice-sqvi.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/splice)) — `50.0%` step reuse (`k = 4`), `686,400` tokens saved (`48.3%`), `0/480` prefix drift
* **Saffron** · Approval-gated AI workflow control plane ([Live](https://saffron-lp0q.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/saffron)) — `136` passing tests, fail-closed GitHub read allowlists
* **Hardline** · Seller-side `BigInt` pricing firewall, HMAC KYA gate & audit ledger ([Live](https://hardline-web.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/hardline)) — `0` floor violations / `1,000` runs; `7,688` solves/sec; *Zyrelyx Global AI Hackathon*[span_4](start_span)[span_4](end_span)

**III. Diagnostics, Control Planes & Protocol Builds**
* **Causality** · Differential distributed-trace latency analyzer ([Live](https://causality-x0qi.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/causality))
* **LedgerFlow** · Payment idempotency, `UNKNOWN` reconciliation & lease simulator ([Live](https://ledgerflow-kj4a.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/ledgerflow))
* **FlowPilot** · GitHub webhook & lease-backed workflow analyzer ([Live](https://flowpilot-642g.onrender.com) · [Code](https://github.com/harishwaranvijayakumar-code/flowpilot))
* **Tether** · Zero-egress Confluence ↔ Jira sign-off governance ([Code](https://github.com/harishwaranvijayakumar-code/tether)) — *Codegeist 2026*
* **Handoff** · Cross-site schedule domino re-router via `postMessage` RPC ([Live](https://harishwaranvijayakumar-code.github.io/handoff/)) — *Open Agentic Web Challenge*
* **Tell** · Deterministic opening-round utility timing scrubber & cue card ([Live](https://harishwaranvijayakumar-code.github.io/tell/) · [Code](https://github.com/harishwaranvijayakumar-code/tell)) — *Cloud9 x JetBrains: Sky's The Limit Hackathon 2026*[span_5](start_span)[span_5](end_span)

---

### No-BS Caveats

* **Benchmarks are controlled, not prod SLAs:** The 11 Redis Lua harnesses inject synthetic faults locally against their own unguarded baselines (with `memory-fallback`). They prove the mechanism works under stated assumptions—not multi-region internet weather.
* **Free-tier demos sleep:** Live apps run on Render's free web tier, so give cold links a few seconds to wake up. On `IndexForge`, `LedgerFlow`, and `FlowPilot`, background workers run inline or on scheduled triggers instead of always-on daemons.
* **Honest blast-radius limits:** `Causality` compares medians (not `p95`/`p99` significance or causal proof); `LedgerFlow` simulates external settlement (zero real money or PCI scope); `Saffron` keeps mutating external writes simulated and approval-gated; `Hardline` uses synthetic catalog data with in-memory state that resets on restart[span_6](start_span)[span_6](end_span).

---

### Stack & Papers I Built From

* **Code & Runtimes:** TypeScript (`Node 22`), Python (`3.12–3.14`), SQL, Redis Lua (`EVAL` / `EVALSHA`)
* **Infra & Frameworks:** PostgreSQL 17, OpenSearch 3.9, Upstash Redis, Jaeger, Hono, Nest.js, Express, Django 5.2, Gunicorn, Next.js 15 / 16.5.3, Atlassian Forge (`nodejs24.x`, Rovo Agent, MCP)[span_7](start_span)[span_7](end_span)
* **CI & Tooling:** `pytest`, `node:test`, Ruff, GitHub Actions, Docker Compose
* **Foundations:** Dean & Barroso (*The Tail at Scale*, *CACM* 2013) · Mirrokni et al. (*Consistent Hashing with Bounded Loads*) · Little's Law & AIMD · AWS Decorrelated-Jitter Backoff · Event-Time Watermarks & Retractions

---

### Let's Talk

Building backend infra, devtools, or AI-agent systems where silent failures cost real money? Always happy to trade engineering notes or chat about early-stage / founding-engineer roles.

[Portfolio](https://harishwaranv.github.io) · [LinkedIn](https://www.linkedin.com/in/harishwaran-vijayakumar) · [harishwaranvijayakumar33@gmail.com](mailto:harishwaranvijayakumar33@gmail.com)
