# Yann Abadie

**Software, Cloud & Security Architect** — designing open-source **Model Context Protocol (MCP)** servers, **safety runtimes for AI coding agents**, and **deterministic compliance & open-data systems** in Python and Rust.

---

## Featured Open-Source Projects — Python, MCP & AI Agent Safety

| Repository | Stack & License | Architecture & Scope |
|---|---|---|
| [**`eu-us-opendata-mcp`**](https://github.com/yannabadie/eu-us-opendata-mcp) | Python 3.10+ · MIT · Official MCP Registry & Glama `A` | Zero-dependency, zero-API-key MCP server querying 5 official EU & U.S. public registries (`DINUM SIRENE/RNE`, `EU TED v3`, `NIH ClinicalTrials v2`, `U.S. CMS NPI`, `Europe PMC/PubMed`). |
| [**`Meta-YGN`**](https://github.com/yannabadie/Meta-YGN) | Rust · MIT · `700+` cross-platform tests | Local-first safety runtime for AI coding agents: AST command parsing, contextual risk scoring, automatic recovery checkpoints, meltdown detection, and adaptive guardrails. |
| [**`official-opendata-mcp-n8n-templates`**](https://github.com/yannabadie/official-opendata-mcp-n8n-templates) | Python · MCP · n8n · MIT (`v1.2.0`) | Ready-to-run MCP client configurations (`Claude`, `Cursor`), zero-dependency Python CLI, and 9 idempotent workflow blueprints with validation filters and zero hardcoded secrets. |
| [**`YGN-SAGE`**](https://github.com/yannabadie/YGN-SAGE) | Python · Rust · MIT | Self-Adaptive Generation Engine: Agent Development Kit with cognitive model routing, evolutionary multi-agent topology, formal verification hooks, and 4-tier memory. |
| [**`mnemo`**](https://github.com/yannabadie/mnemo) | Python · MIT | MCP workflow for reviewing engineering and operational decisions when underlying facts change, with versioned provenance memory and server-checked exports. |
| [**`nexus-swarm-os`**](https://github.com/yannabadie/nexus-swarm-os) | Python · MIT | Multi-model collaborative agent orchestration platform with native LLM drivers, cross-model verification, and built-in security controls. |

---

## Open-Source EU RegTech & CI/CD Verifiers (MIT, Zero-Dependency)

- [**`cra-sbom-guard`**](https://github.com/yannabadie/cra-sbom-guard) (`v1.0.0`, [GitHub Marketplace](https://github.com/marketplace/actions/cra-sbom-guard-eu-cyber-resilience-act-art-14-scanner)) — Zero-dependency Node 20 GitHub Action, CLI & web scanner for EU Cyber Resilience Act Art. 14 (`CycloneDX 1.5` + `OSV.dev` + `CISA KEV`).
- [**`ai-act-art50-guard`**](https://github.com/yannabadie/ai-act-art50-guard) (`v1.0.0`, [Web Scanner](https://yannabadie.github.io/ai-act-art50-guard/)) — Zero-dependency EU AI Act Art. 50 transparency scanner & risk classifier.
- [**`accessikit-eaa-rgaa`**](https://github.com/yannabadie/accessikit-eaa-rgaa) (`v1.0.0`, [Web Auditor](https://yannabadie.github.io/accessikit-eaa-rgaa/)) — Zero-dependency 12-rule WCAG 2.1 AA / EAA / RGAA v5 auditor & official accessibility declaration generator.
- [**`facturx-france-2027`**](https://github.com/yannabadie/facturx-france-2027) (`v1.1.1`, [GitHub Marketplace](https://github.com/marketplace/actions/factur-x-france-2026-2027-validator-en-16931-pdf-a-3)) — Zero-dependency Python CLI & GitHub Action for deterministic EN 16931 / Factur-X PDF/A-3 XML validation.

---

## Public Open-Data Explorers & Live Endpoints

- [**Observatoire ADEME DPE & Artisans RGE — 100 French Cities**](https://yannabadie.github.io/observatoire-dpe-rge-france/) — Official ADEME DPE A–G energy performance breakdown & live browser-side RGE contractor lookup (`data.ademe.fr` + DINUM SIRENE).
- [**EU Public Tenders & Open-Data Explorer — 60 EU Country × CPV Sector Markets**](https://yannabadie.github.io/eu-tenders-opendata-explorer/) — Live EU TED v3 active procurement explorer across 10 European countries and 6 CPV sectors.
- [**Hosted Official-API MCP Actors**](https://apify.com/yannabadie) & [**Edge-Cached Open-Data REST Gateway**](https://rapidapi.com/YannAbadie/api/eu-us-official-open-data-intelligence1) — Live MCP and REST endpoints over European & U.S. government, healthcare, and scientific registries.

---

*Engineering case studies & architecture notes: [yannabadie.github.io](https://yannabadie.github.io/)*

## New: B2B Email Deliverability & AI Search (GEO) Automation Kit (`n8n` · `Make` · `MCP`)
- **Starter Kit (MIT, ready-to-import JSON workflows & Python CLIs)**: [yannabadie/apify-b2b-deliverability-geo-workflows](https://github.com/yannabadie/apify-b2b-deliverability-geo-workflows)
- **Bulk Email Verifier, SPF/DMARC & Anti-Spam Gateway Auditor (`$0.70/1k`, Mailinblack/Proofpoint/Mimecast detection)**: [Apify Store](https://apify.com/yannabadie/b2b-email-deliverability-gateway-verifier?fpr=zuvzfw)
- **AI Search GEO, `llms.txt`, 11-Bot `robots.txt` Matrix & Sitemap SEO Auditor (`$1.20/1k` URLs)**: [Apify Store](https://apify.com/yannabadie/ai-search-geo-llms-txt-sitemap-auditor?fpr=zuvzfw)
