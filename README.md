# German Corporate Compliance, Accessibility (BFSG / EAA) & Cyber-Hygiene Benchmarks (2026)

[![WCAG 2.2 AA · Liebreich](https://liebreichsoftware.com/api/v1/badge.svg?domain=liebreichsoftware.com&kind=bfsg)](https://liebreichsoftware.com/verify/?domain=liebreichsoftware.com)
[![Cyber Hygiene · Liebreich](https://liebreichsoftware.com/api/v1/badge.svg?domain=liebreichsoftware.com&kind=cyber)](https://liebreichsoftware.com/verify/?domain=liebreichsoftware.com)

Open, reproducible empirical compliance datasets covering **140 major German corporations and e-commerce platforms** (**DAX 40**, **MDAX 50**, and **Top 50 German Online Shops**), audited deterministically by **[Liebreich Software](https://liebreichsoftware.com/)** across:

1. **WCAG 2.2 Level AA / EN 301 549 / German BFSG (§ 14)** — 26 deterministic DOM, contrast, ARIA, form-label, landmark, and mandatory accessibility-statement checks (`BarrierPulseEngine`).
2. **NIS2 (§ 30 BSIG) & Email/Web Cyber Hygiene** — SPF (RFC 7208 10-lookup limit), DMARC (`none` / `quarantine` / `reject`), CAA, TLS 1.2/1.3 certificate posture, HTTP security headers, and RDAP registration signals (`DomainTrustEngine`).

---

## Snapshot `2026-11` — Exact Primary-Source Cohort Metrics

| Cohort | Cyber Audited | Crawlable Homepages (BFSG) | Avg. Cyber Score | Avg. BFSG Score | Weak / Missing DMARC (`none` or absent) | Missing § 14 Statement | Open CSV Dataset | Full Study (EN / DE) |
|---|---:|---:|---:|---:|---:|---:|---|---|
| **DAX 40** | `40 / 40` | `27 / 40` | `78.4 / 100` | `15.9 / 100` | `6` | `22` | [`dax-40-benchmark-2026.csv`](data/2026-11/dax-40-benchmark-2026.csv) | [English](https://liebreichsoftware.com/research/dax-40-bfsg-nis2-benchmark-2026/) · [Deutsch](https://liebreichsoftware.com/studien/dax-40-bfsg-cyber-benchmark-2026/) |
| **MDAX 50** | `48 / 50` | `36 / 50` | `73.1 / 100` | `5.4 / 100` | `9` | `25` | [`mdax-50-benchmark-2026.csv`](data/2026-11/mdax-50-benchmark-2026.csv) | [English](https://liebreichsoftware.com/research/mdax-50-bfsg-cyber-benchmark-2026/) · [Deutsch](https://liebreichsoftware.com/studien/mdax-50-bfsg-cyber-benchmark-2026/) |
| **Top 50 Online Shops** | `50 / 50` | `24 / 50` | `71.4 / 100` | `13.2 / 100` | `14` | `7` | [`top-50-online-shops-bfsg-2026.csv`](data/2026-11/top-50-online-shops-bfsg-2026.csv) | [Deutsch](https://liebreichsoftware.com/studien/top-50-online-shops-bfsg-2026/) |

### Headline Takeaways (November 2026 Baseline)
- **Zero MDAX-50 websites reached `>= 90/100`** on deterministic WCAG 2.2 AA / BFSG checks (`0 / 36` publicly crawlable homepages), despite the German *Barrierefreiheitsstärkungsgesetz* (BFSG) having entered into force on **28 June 2025** with fines up to **€100,000** (§ 37 BFSG).
- **`29` out of `138` audited corporate and e-commerce domains** still publish either no DMARC record or a non-enforcing `p=none` policy, leaving supplier, customer, and investor email channels exposed to spoofing under **§ 30 BSIG (NIS2)**.
- **`54` crawlable corporate and retail homepages** across the three cohorts lack a machine-discoverable **§ 14 BFSG Accessibility Statement** (*Barrierefreiheitserklärung*) link.

---

## Reproduce or Audit Any Domain Yourself (Free Live Tools, REST & MCP)

Every score in this repository is produced by deterministic rule engines (zero LLM hallucinations, zero tracking cookies):

- **Global B2B Company, Tech-Stack & Hiring-Intent Enricher:** <https://liebreichsoftware.com/tools/b2b-company-enrichment/>
- **360° GDPR / TDDDG + WCAG / BFSG + Imprint + Cyber Scorecard:** <https://liebreichsoftware.com/tools/de/website-rechtssicherheit-check/>
- **WCAG 2.2 AA & § 14 BFSG Live Checker:** <https://liebreichsoftware.com/tools/bfsg-accessibility-check/>
- **NIS2 & EU DORA Supplier KYB Dossier:** <https://liebreichsoftware.com/tools/nis2-supplier-check/>
- **XRechnung 3.0 & ZUGFeRD (EN 16931) Validator & Printable Viewer:** <https://liebreichsoftware.com/tools/de/xrechnung-zugferd-pruefen/>

### Connect via Model Context Protocol (MCP) or REST API
AI agents (Claude Code, Cursor, Windsurf, OpenAI, LangGraph) can query all **12 deterministic tools** immediately with zero signup:

```json
{
  "mcpServers": {
    "liebreich": {
      "type": "http",
      "url": "https://liebreichsoftware.com/mcp"
    }
  }
}
```

Need `120 req/min` and `100 %` unlocked HTML/server remediation snippets? Autonomous agents and developers can provision a **€19 Prepaid Wallet (500 Pro calls, never expires)** at **<https://liebreichsoftware.com/agents/>** or **<https://liebreichsoftware.com/pricing/>**.

---

## Integrity & Citation (`CC-BY-4.0`)

SHA-256 digests for all CSV artifacts are recorded in [`data/2026-11/MANIFEST.sha256`](data/2026-11/MANIFEST.sha256). All CSV exports neutralize OWASP spreadsheet formula prefixes (`=`, `+`, `-`, `@`).

Licensed under **[CC-BY-4.0](LICENSE)** — journalists, researchers, DPOs, and auditors are welcome to republish charts and excerpts with attribution linking to **[Liebreich Software](https://liebreichsoftware.com/)**.
