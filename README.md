# R7Lab — Zero-API-Key MCP Servers, Live Intelligence Terminals & Standalone Developer CLIs

[![Free Hosted MCP](https://img.shields.io/badge/Hosted_MCP-r7ai.xyz%2Fmcp-6366F1?style=flat-square)](https://r7ai.xyz/mcp)
[![PQC-Radar](https://img.shields.io/badge/PQC_Prober-pqc.r7ai.xyz-0EA5E9?style=flat-square)](https://pqc.r7ai.xyz)
[![Apify Store](https://img.shields.io/badge/Apify_Store-r7lab-00C795?style=flat-square&logo=apify)](https://apify.com/r7lab)
[![Agensi Skills](https://img.shields.io/badge/Agensi_Pro_CLIs-r7lab-F59E0B?style=flat-square)](https://www.agensi.io/creators/r7lab)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](https://github.com/R7lab/r7lab-mcp-actors)

**Zero signup. Zero API keys. Zero headless browsers.**  
R7Lab ships lightweight **MIT open-source Python stdlib MCP servers** (stdio + Streamable HTTP + multi-arch GHCR OCI), **free live web terminals**, and **offline standalone Pro CLI suites** for security, AI search (GEO/AEO), Web3, quant, crypto, SRE, API security, and design QA.

```bash
# Connect all 20 free hosted MCP tools in Claude Code (no key required)
claude mcp add --transport http r7lab https://r7ai.xyz/mcp

# Or install the 4 R7Lab Agent Skills (Claude Code, Cursor, Codex, Gemini CLI)
npx skills add R7lab/r7lab-mcp-actors
```

---

## Flagship #1 — Flint OS (Live Survival Clock)

[![Flint OS](https://img.shields.io/badge/Flint_OS-v0.1.0-F59E0B?style=flat-square&logo=github)](https://github.com/R7lab/flint-os)
[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-r7ai.xyz%2Fflint-10B981?style=flat-square)](https://r7ai.xyz/flint)
[![License: MIT](https://img.shields.io/badge/MIT-Zero_Deps-38BDF8?style=flat-square)](https://github.com/R7lab/flint-os/blob/main/LICENSE)

**[R7lab/flint-os](https://github.com/R7lab/flint-os)** — *Zero-token survival operating system for autonomous AI agents.*  
5-Law `AGENTS.md` Constitution · Cortisol/Dopamine drive · 0-token Python stdlib sentinel · zero-drift `STATE.md` rotation · strict allowlist dashboard exporter. **No coin. No token. No waitlist. MIT.**  
Live verifiable survival ledger (`$0.00` honest revenue, real 30-day lease countdown, public wallets, arenas & kill log): **[r7ai.xyz/flint](https://r7ai.xyz/flint)**.

---

## Standalone Open-Source Official MCP Registry Suite (14 Flagship Servers)

MIT-licensed, **zero-dependency Python stdlib** servers (with multi-arch `ghcr.io/r7lab/*` OCI containers), published directly to the Official MCP Registry (`12` standalone MIT GHCR OCI servers + `pqc-radar` + `r7lab-mcp-actors`):

| Repository | Registry ID | Version | Runtime / OCI | Focus |
| :--- | :--- | :---: | :--- | :--- |
| [**`R7lab/r7lab-mcp-actors`**](https://github.com/R7lab/r7lab-mcp-actors) | `io.github.R7lab/r7lab-mcp-actors` | `1.8.0` | **20 hosted tools** (`r7ai.xyz/mcp`) + `--stdio` CLI bridge | GEO/AEO, YC 6,425+ startups, TrustMRR, App/Play/Chrome stores, HN, Substack, Podcasts, arXiv, Korea Intel & Web3/DeFi |
| [**`R7lab/pqc-radar`**](https://github.com/R7lab/pqc-radar) | `io.github.R7lab/pqc-radar` | `1.1.1` | Remote MCP + `ghcr.io/r7lab/pqc-radar:1.1.0` + CI Action | 5-group NIST ML-KEM / CNSA 2.0 TLS 1.3 (RFC 8446 HRR), X.509 expiry & SSH `:22` KEXINIT wire prober |
| [**`R7lab/agent-security-mcp`**](https://github.com/R7lab/agent-security-mcp) | `io.github.R7lab/agent-security-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/agent-security-mcp:1.0.0` | Offline AI agent skill, MCP JSON & prompt-injection / exfil security auditor |
| [**`R7lab/docker-k8s-security-mcp`**](https://github.com/R7lab/docker-k8s-security-mcp) | `io.github.R7lab/docker-k8s-security-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/docker-k8s-security-mcp:1.0.0` | Offline Dockerfile, Docker Compose & Kubernetes CIS/NSA security auditor + SARIF 2.1.0 |
| [**`R7lab/pr-review-mcp`**](https://github.com/R7lab/pr-review-mcp) | `io.github.R7lab/pr-review-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/pr-review-mcp:1.0.0` | Offline Git diff security audit, breaking-change detection, PR checklist & SARIF 2.1.0 |
| [**`R7lab/postgres-optimizer-mcp`**](https://github.com/R7lab/postgres-optimizer-mcp) | `io.github.R7lab/postgres-optimizer-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/postgres-optimizer-mcp:1.0.0` | Offline PostgreSQL schema, `EXPLAIN` JSON, migration lock & concurrent index optimizer |
| [**`R7lab/i18n-qa-mcp`**](https://github.com/R7lab/i18n-qa-mcp) | `io.github.R7lab/i18n-qa-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/i18n-qa-mcp:1.0.0` | Offline i18n localization QA, ICU/placeholder validator, RTL check & pseudo-locale generator |
| [**`R7lab/web3-safety-mcp`**](https://github.com/R7lab/web3-safety-mcp) | `io.github.R7lab/web3-safety-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/web3-safety-mcp:1.0.0` | Token rug check, wallet risk, DeFi yields, stablecoin pegs & multi-chain gas |
| [**`R7lab/geo-seo-mcp`**](https://github.com/R7lab/geo-seo-mcp) | `io.github.R7lab/geo-seo-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/geo-seo-mcp:1.0.0` | AI Search GEO/AEO readiness, `/llms.txt` & AI crawler `robots.txt` auditing |
| [**`R7lab/crypto-arb-mcp`**](https://github.com/R7lab/crypto-arb-mcp) | `io.github.R7lab/crypto-arb-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/crypto-arb-mcp:1.0.0` | Crypto perps funding, Kimchi premium & prediction-market arbitrage |
| [**`R7lab/incident-postmortem-mcp`**](https://github.com/R7lab/incident-postmortem-mcp) | `io.github.R7lab/incident-postmortem-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/incident-postmortem-mcp:1.0.0` | Production incident postmortem, log forensics & SLO burn-rate analysis |
| [**`R7lab/quant-signal-mcp`**](https://github.com/R7lab/quant-signal-mcp) | `io.github.R7lab/quant-signal-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/quant-signal-mcp:1.0.0` | Equities & crypto multi-factor quant signals, walk-forward backtest & risk sizing |
| [**`R7lab/openapi-security-mcp`**](https://github.com/R7lab/openapi-security-mcp) | `io.github.R7lab/openapi-security-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/openapi-security-mcp:1.0.0` | OpenAPI OWASP API Top-10, security headers, SARIF & latency auditing |
| [**`R7lab/ui-design-audit-mcp`**](https://github.com/R7lab/ui-design-audit-mcp) | `io.github.R7lab/ui-design-audit-mcp` | `1.0.0` | stdio + HTTP + `ghcr.io/r7lab/ui-design-audit-mcp:1.0.0` | Offline UI/UX design system, WCAG 2.1 contrast, token extractor & CRO auditing |

---

## Live Zero-Key Public Terminals

Open any terminal directly in your browser — no login, no waitlist, no API key:

| Terminal | Live URL | What It Covers |
| :--- | :--- | :--- |
| **Crypto & DeFi Terminal** | [**`r7ai.xyz/crypto`**](https://r7ai.xyz/crypto) | 60-page live crypto market, safety, yield & stablecoin intelligence terminal |
| **AI Search GEO Leaderboard** | [**`r7ai.xyz/geo/sites`**](https://r7ai.xyz/geo/sites) | 100-brand AI Search readiness leaderboard (+ live auditor at [`r7ai.xyz/geo`](https://r7ai.xyz/geo)) |
| **Post-Quantum TLS Census** | [**`pqc.r7ai.xyz`**](https://pqc.r7ai.xyz) | 141-domain NIST ML-KEM / CNSA 2.0 TLS 1.3 & SSH wire prober + Remote MCP |
| **Prediction Markets Arb** | [**`r7ai.xyz/arb`**](https://r7ai.xyz/arb) | Live Kalshi × Polymarket × Manifold probability spread & arbitrage scanner |
| **Korea Kimchi & Perp Basis** | [**`r7ai.xyz/kimchi`**](https://r7ai.xyz/kimchi) | Real-time Upbit/Bithumb/Coinone Kimchi Premium & Hyperliquid/OKX/Kraken funding |
| **Verified SaaS MRR & M&A** | [**`r7ai.xyz/mrr`**](https://r7ai.xyz/mrr) | TrustMRR verified startup MRR, 30d/all-time revenue & `/acquire` multiples |
| **Y Combinator Intelligence** | [**`r7ai.xyz/yc`**](https://r7ai.xyz/yc) | 6,425+ YC startups, batch analytics, founder handles & salary-banded roles |
| **Chrome MV3 Security Audit** | [**`r7ai.xyz/ext`**](https://r7ai.xyz/ext) | Chrome Extension MV3 permission security auditor & App/Play Store radar |
| **Streamable-HTTP MCP Hub** | [**`r7ai.xyz/mcp`**](https://r7ai.xyz/mcp) | 20 free pure-HTTP MCP tools (`15 calls/hr` free + `$0.01–$0.02` x402 USDC overflow) |

---

## Standalone Zero-Key Pro CLI Suites (16 Paid `$5–$9` + 1 Free · One-Time on Agensi)

Offline-ready Python 3 CLI bundles you can run anywhere or attach directly inside your coding agent — one-time purchase, zero recurring subscriptions, zero API keys:

| Pro Suite | Price | Capabilities |
| :--- | :---: | :--- |
| [**Dockerfile, Compose & Kubernetes Manifest Security Pro**](https://www.agensi.io/skills/dockerfile-compose-kubernetes-manifest-security-pro) | `$9` | 100% offline CIS/NSA auditor for Dockerfiles, Compose YAML & K8s manifests (redacted secrets, patches, SARIF 2.1.0) |
| [**AI Agent Skill & Prompt-Injection Security Auditor Pro**](https://www.agensi.io/skills/ai-agent-skill-prompt-injection-security-auditor-pro) | `$9` | Offline scanner for `SKILL.md`, MCP JSON, prompts & tool scripts (Unicode smuggling, prompt injection, exfil sinks) |
| [**Postgres SQL Schema, EXPLAIN Plan & Index Optimizer Pro**](https://www.agensi.io/skills/postgres-sql-schema-explain-plan-index-optimizer-pro) | `$9` | 100% offline Postgres `.sql` schema/migration & `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` index optimizer |
| [**Website Security, PQC TLS and AI Search Pro Suite**](https://www.agensi.io/skills/website-security-pqc-tls-and-ai-search-pro-suite) | `$9` | Batch 100-domain PQC TLS + GEO/AEO + Chrome CRX3 audits -> Markdown/CSV/JSON |
| [**B2B Lead Export, Outreach and Market Intel Pro**](https://www.agensi.io/skills/b2b-lead-export-outreach-and-market-intel-pro) | `$9` | YC + HN hiring + Podcast host emails + arXiv + Korea Crypto + Prediction Markets -> CRM CSV |
| [**OpenAPI Spec, OWASP API Security & Latency Auditor Pro**](https://www.agensi.io/skills/openapi-spec-owasp-api-security-latency-auditor-pro) | `$9` | OpenAPI OWASP API Top-10 findings, schema diffs, SARIF & latency audit reports |
| [**UI/UX Design System, WCAG Contrast & CRO Audit Pro**](https://www.agensi.io/skills/ui-ux-design-system-wcag-contrast-cro-audit-pro) | `$9` | Design system consistency, WCAG 2.1 contrast checks, token extraction & CRO audits |
| [**Equities & Crypto Multi-Factor Quant Signal & Risk CLI Pro**](https://www.agensi.io/skills/equities-crypto-multi-factor-quant-signal-risk-cli-pro) | `$9` | Multi-factor signals, walk-forward backtests & ATR / quarter-Kelly risk sizing |
| [**AI Search GEO, AEO & `/llms.txt` Technical Audit Suite Pro**](https://www.agensi.io/skills/ai-search-geo-aeo-llms-txt-technical-audit-suite-pro) | `$9` | Full GEO/AEO scoring, `/llms.txt`, 10-bot crawler matrix & technical remediation |
| [**Motion Graphic Explainer & Data-Chart Video Studio Pro**](https://www.agensi.io/skills/motion-graphic-explainer-data-chart-video-studio-pro) | `$9` | Deterministic JSON-to-video explainer & animated data-chart renderer |
| [**Git Diff, PR Security & Breaking-Change Review CLI Pro**](https://www.agensi.io/skills/git-diff-pr-security-breaking-change-review-cli-pro) | `$7` | 100% offline unified-diff & git-diff reviewer (breaking Python/JS/TS/Go signatures, redacted secrets, SARIF 2.1.0) |
| [**i18n Localization QA, Placeholder & Pseudo-Locale Pro**](https://www.agensi.io/skills/i18n-localization-qa-placeholder-pseudo-locale-pro) | `$7` | Offline QA for JSON, ARB, iOS `.strings`, Android `strings.xml` & `.po` bundles (missing keys & broken ICU/printf) |
| [**Prod Incident Postmortem, Log Forensics & SLO Runbook Pro**](https://www.agensi.io/skills/prod-incident-postmortem-log-forensics-slo-runbook-pro) | `$7` | Automated incident timeline, log forensics & SLO burn-rate runbook generator |
| [**Web3 Pre-Trade Safety, Wallet Audit & DeFi Yield Pro CLI**](https://www.agensi.io/skills/web3-pre-trade-safety-wallet-audit-defi-yield-pro-cli) | `$7` | Pre-trade token safety verdict, multi-chain wallet risk & DeFi yield scanner CLI |
| [**Crypto Perps Funding, Arbitrage & Technical Scanner Pro CLI**](https://www.agensi.io/skills/crypto-perps-funding-arbitrage-technical-scanner-pro-cli) | `$7` | Perp funding spreads, cross-venue arbitrage & technical scanner CLI |
| [**Voiced Data-Story Vertical Video Studio (1080x1920)**](https://www.agensi.io/skills/voiced-data-story-vertical-video-studio-1080x1920) | `$5` | Turn one JSON storyboard into a 1080x1920 voiced vertical MP4 with animated KPIs, bars & kinetic captions |
| [**Viral Shortform Video Hook, Retention & Storyboard Builder**](https://www.agensi.io/skills/viral-shortform-video-hook-retention-storyboard-builder) | `Free` | Hook, retention curve & scene-by-scene storyboard generator |

Browse the full catalog: [**`agensi.io/creators/r7lab`**](https://www.agensi.io/creators/r7lab)

---

## Bulk & Autonomous Agent Rails

- **Apify 256 MB Pure-HTTP Actors**: [`apify.com/r7lab`](https://apify.com/r7lab)
- **x402 v2 Pay-Per-Call Discovery Catalog** (Base / Polygon USDC via PayAI): [`r7ai.xyz/.well-known/x402`](https://r7ai.xyz/.well-known/x402) · [`pqc.r7ai.xyz/.well-known/x402`](https://pqc.r7ai.xyz/.well-known/x402)
- **Glama MCP Listing**: [`glama.ai/mcp/servers/R7lab/r7lab-mcp-actors`](https://glama.ai/mcp/servers/R7lab/r7lab-mcp-actors)
