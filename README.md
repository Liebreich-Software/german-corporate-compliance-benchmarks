# German Corporate & Financial Compliance Benchmarks 2026 (190 Institutions — EU DORA, NIS2 & BFSG / EAA)

[![WCAG 2.2 AA · Liebreich](https://liebreichsoftware.com/api/v1/badge.svg?domain=liebreichsoftware.com&kind=bfsg)](https://liebreichsoftware.com/verify/?domain=liebreichsoftware.com)
[![Cyber Hygiene · Liebreich](https://liebreichsoftware.com/api/v1/badge.svg?domain=liebreichsoftware.com&kind=cyber)](https://liebreichsoftware.com/verify/?domain=liebreichsoftware.com)

Open, reproducible empirical compliance datasets covering **190 major German corporations, banks, insurers, and e-commerce platforms** (**DAX 40**, **MDAX 50**, **Top 50 Banks, Sparkassen, FinTechs & Insurers**, and **Top 50 German Online Shops**), audited deterministically by **[Liebreich Software](https://liebreichsoftware.com/)** across:

1. **EU DORA (Regulation (EU) 2022/2554) & NIS2 (§ 30 BSIG) Cyber Hygiene** — SPF (RFC 7208 10-lookup limit), DMARC (`none` / `quarantine` / `reject`), CAA, TLS 1.2/1.3, RFC 9116 `security.txt`, and **ISO 17442 GLEIF LEI** verification (`DomainTrustEngine` + `VatPulseEngine`).
2. **WCAG 2.2 Level AA / EN 301 549 / German BFSG (§ 1 Abs. 2 Nr. 3 & § 14)** — 26 deterministic DOM, contrast, ARIA, form-label, landmark, and mandatory accessibility-statement checks (`BarrierPulseEngine`).

---

## Snapshot `2026-12` — DACH-BFSG-Transparenz-Index (66 Domains, B2B2B-Agentur-Edition)

> **Für Shopware-, Shopify- & WooCommerce-Agenturen (DACH):** Betreuen Sie 10 bis 200 Kunden-Shops unter dem **Barrierefreiheitsstärkungsgesetz (BFSG / WCAG 2.2 AA)** und **NIS2 (§ 30 BSIG)**? Dieser offene, reproduzierbare Datensatz zeigt an **66 realen DACH-Domains** (inkl. Ed25519-signiertem Nachweis, CC-BY-4.0), welche konkreten DOM-, Kontrast-, Formular- und § 14-Mängel im Live-Betrieb auftreten — und wie Agenturen Kunden-Portfolios automatisiert prüfen.

- **Interaktiver Live-Index & kostenloser Re-Scan (0 €):** <https://liebreichsoftware.com/bfsg-index/> · <https://liebreichsoftware.com/verify/>
- **Offener 2026-12 Datensatz (66 Domains, Ed25519-signiert):** [`dach-bfsg-transparenz-index-2026.csv`](data/2026-12/dach-bfsg-transparenz-index-2026.csv) · [`dach-bfsg-transparenz-index-2026.json`](data/2026-12/dach-bfsg-transparenz-index-2026.json)
- **Direkte Self-Serve-Agentur-Pakete (sofort einsatzbereit, DE-Rechnung):**
  - **Multi-Domain-Compliance-Paket (bis 50 Kunden-Domains, `€199` einmalig):** <https://liebreichsoftware.com/pricing/?plan=nis2-199&src=dach_gh_benchmark>
  - **360°-Shop-Audit-Bundle (BFSG + DSGVO/TDDDG + Impressum + Cyber, `€199`):** <https://liebreichsoftware.com/pricing/?plan=bundle-360-199&src=dach_gh_benchmark>
  - **Agentur-CI / White-Label-API (`120 req/min`, `€49/Monat`):** <https://liebreichsoftware.com/pricing/?plan=api-pro-49&src=dach_gh_benchmark>
- **Automatisierte Kunden-Shop-Prüfung in GitHub Actions:** [`Liebreich-Software/eu-compliance-action@v1`](https://github.com/Liebreich-Software/eu-compliance-action)

---

## Snapshot `2026-11` — Exact Primary-Source Cohort Metrics (`190` Entities)

| Cohort | Cyber Audited | Crawlable Homepages (BFSG) | Avg. Cyber Score | Avg. BFSG Score | Weak / Missing DMARC (`none` or absent) | Missing § 14 Statement | Open CSV Dataset | Full Study (EN / DE) |
|---|---:|---:|---:|---:|---:|---:|---|---|
| **Top 50 Banks & Insurers (EU DORA)** | `50 / 50` | `45 / 50` | `72.5 / 100` | `15.5 / 100` | `17` | `13` | [`banks-insurers-50-dora-bfsg-2026.csv`](data/2026-11/banks-insurers-50-dora-bfsg-2026.csv) | [English](https://liebreichsoftware.com/research/german-banks-insurers-dora-bfsg-benchmark-2026/) · [Deutsch](https://liebreichsoftware.com/studien/top-50-banken-versicherer-dora-bfsg-2026/) |
| **DAX 40** | `40 / 40` | `27 / 40` | `78.4 / 100` | `15.9 / 100` | `6` | `22` | [`dax-40-benchmark-2026.csv`](data/2026-11/dax-40-benchmark-2026.csv) | [English](https://liebreichsoftware.com/research/dax-40-bfsg-cyber-benchmark-2026/) · [Deutsch](https://liebreichsoftware.com/studien/dax-40-bfsg-cyber-benchmark-2026/) |
| **MDAX 50** | `48 / 50` | `36 / 50` | `73.1 / 100` | `5.4 / 100` | `9` | `25` | [`mdax-50-benchmark-2026.csv`](data/2026-11/mdax-50-benchmark-2026.csv) | [English](https://liebreichsoftware.com/research/mdax-50-bfsg-cyber-benchmark-2026/) · [Deutsch](https://liebreichsoftware.com/studien/mdax-50-bfsg-cyber-benchmark-2026/) |
| **Top 50 Online Shops** | `50 / 50` | `24 / 50` | `71.4 / 100` | `13.2 / 100` | `14` | `7` | [`top-50-online-shops-bfsg-2026.csv`](data/2026-11/top-50-online-shops-bfsg-2026.csv) | [Deutsch](https://liebreichsoftware.com/studien/top-50-online-shops-bfsg-2026/) |

### Headline Takeaways (November 2026 Baseline)
- **EU DORA Financial Sector Posture:** Across `50` audited German banks, Sparkassen, FinTechs, and insurers, the average external cyber-hygiene score is **`72.5/100`**, **`17` financial institutions** lack an enforcing DMARC policy (`quarantine`/`reject`), and **`44` official 20-character ISO 17442 GLEIF LEIs** were cross-verified (`0` `LAPSED`).
- **`46` out of `188` audited corporate, financial, and retail domains** still publish either no DMARC record or a non-enforcing `p=none` policy.
- **`67` crawlable homepages** across the four cohorts lack a machine-discoverable **§ 14 BFSG Accessibility Statement** (*Barrierefreiheitserklärung*) link.

---

## Reproduce or Audit Any Domain Yourself (Free Live Tools, REST & MCP)

Every score in this repository is produced by deterministic rule engines (zero LLM hallucinations, zero tracking cookies):

- **Global B2B Company, Tech-Stack & Hiring-Intent Enricher:** <https://liebreichsoftware.com/tools/b2b-company-enrichment/>
- **360° GDPR / TDDDG + WCAG / BFSG + Imprint + Cyber Scorecard:** <https://liebreichsoftware.com/tools/de/website-rechtssicherheit-check/>
- **WCAG 2.2 AA & § 14 BFSG Live Checker:** <https://liebreichsoftware.com/tools/bfsg-accessibility-check/>
- **EU DORA & NIS2 Supplier KYB Dossier:** <https://liebreichsoftware.com/tools/nis2-supplier-check/>
- **XRechnung 3.0 & ZUGFeRD (EN 16931) Validator & Printable Viewer:** <https://liebreichsoftware.com/tools/de/xrechnung-zugferd-pruefen/>

### Connect via Python SDK, Model Context Protocol (MCP), or REST API
Reproduce any row deterministically in Python (`pip install liebreich`) with built-in **Ed25519 cryptographic attestation verification**:

```python
from liebreich import LiebreichClient

client = LiebreichClient()
report = client.audit_website_360("https://liebreichsoftware.com")
assert client.verify_attestation(report)["valid"]
```

Or connect AI agents (Claude Code, Cursor, Windsurf, OpenAI, LangGraph) to all **12 deterministic MCP tools** immediately with zero signup:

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
