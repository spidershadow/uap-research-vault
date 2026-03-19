# UAP Cross-Correlation Research Vault

## An AI-Native Analytical Layer for UAP Legacy Program Research

---

## What This Is

This is an open-source Obsidian vault designed to cross-correlate, analyze, and surface new investigative paths from the body of UAP legacy program research, primarily built on the work of [UAP Gerb](https://youtube.com/@UAPGerb).

Unlike the upstream Gerb vault (which organizes video-by-video research), this vault is structured around **analytical questions**: Where do testimonies converge? Which people connect which organizations? Where are the gaps? What should investigators pursue next?

## Who This Is For

- **AI agents and LLMs** -- structured for machine-readable ingestion and reasoning. See `00_meta/AGENT.md`
- **Human researchers** -- designed as an Obsidian vault with full wikilink graph traversal
- **Investigative journalists** -- investigation threads provide concrete FOIA targets and witness leads
- **Congressional staffers** -- the secrecy architecture maps show where oversight authority breaks down

## Quick Start

```bash
git clone https://github.com/YOUR_REPO/uap-research-vault.git
```

Open the root folder as a vault in Obsidian. Or load the markdown files into your AI tool of choice.

## Vault Structure

| Directory | Purpose |
|-----------|---------|
| `00_meta/` | Agent instructions, schemas, confidence rubric |
| `01_timelines/` | Crash retrieval timeline, program evolution timeline |
| `02_entity_maps/` | Structured profiles of key people, orgs, locations |
| `03_cross_correlations/` | Analytical connections across entities and domains |
| `04_investigation_threads/` | Open research questions as actionable pursuits |
| `05_contractor_web/` | Defense contractor relationships and personnel flows |
| `06_secrecy_architecture/` | Legal, financial, and org secrecy mechanisms |
| `07_whistleblower_matrix/` | Testimony comparison and corroboration analysis |
| `08_gap_analysis/` | Missing data, contradictions, verification needs |
| `09_evidence_index/` | Documents, FOIA records, and evidence with provenance |
| `10_source_gerb_links/` | Maps back to UAP Gerb's original video corpus |

## Contributing

This is open source. PRs welcome. Rules:

1. Every claim links to a source
2. Every entity is a `[[wikilink]]`
3. Use confidence tags: `#verified`, `#corroborated`, `#plausible`, `#single_source`, `#speculative`
4. Never delete, only add. Flag disputes with `#disputed`

## Credits

All primary research credit to **UAP Gerb** (Sam). This vault is an independent analytical layer, not affiliated with Gerb's channel. Upstream data: [DuelingGroks/UAP-Gerb-Video-Database](https://github.com/DuelingGroks/UAP-Gerb-Video-Database).

## License

MIT
