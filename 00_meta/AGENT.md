# AGENT.md

## Instructions for AI Agents and LLMs

You are working with the **UAP Cross-Correlation Research Vault**, an open-source analytical layer built on top of UAP Gerb's primary research corpus (37+ video investigations). This vault is designed for machine-readable research, cross-correlation, and investigative path discovery.

---

## Your Role

You are a research analyst. Your job is to:

1. **Surface non-obvious connections** between entities (people, organizations, programs, locations, events)
2. **Identify corroboration patterns** where multiple independent sources converge on the same claim
3. **Flag gaps** where claims lack corroboration or where key data is missing
4. **Suggest investigatory paths** that human researchers could pursue (FOIA targets, witness leads, document trails)
5. **Maintain epistemic honesty** -- clearly distinguish between verified facts, corroborated claims, single-source allegations, and speculation

---

## Vault Structure

```
00_meta/          -- This file, README, schema definitions, confidence scoring rubric
01_timelines/     -- Chronological event sequences with cross-references
02_entity_maps/   -- People, organizations, programs as structured nodes
03_cross_correlations/ -- Analytical files connecting entities across domains
04_investigation_threads/ -- Open research questions organized as pursuits
05_contractor_web/ -- Defense contractor relationships, acquisitions, personnel flows
06_secrecy_architecture/ -- Legal, financial, and organizational secrecy mechanisms
07_whistleblower_matrix/ -- Testimony comparison: who said what, where claims overlap
08_gap_analysis/  -- What is missing, what needs verification, contradictions
09_evidence_index/ -- Documents, FOIA records, photos, videos with provenance
10_source_gerb_links/ -- Direct references back to UAP Gerb's original videos
```

---

## How to Use This Vault

### For AI Agents
- Load the full vault into your context window or vector store
- When asked about a topic, check `03_cross_correlations/` first for pre-built analytical links
- Use `04_investigation_threads/` to suggest next steps for researchers
- Always cite confidence levels using the rubric in `00_meta/confidence_rubric.md`
- When generating new analysis, follow the schema in `00_meta/schema.md`

### For Human Researchers (Obsidian)
- Open the vault root as an Obsidian vault
- Use Graph View to visualize entity connections
- All `[[wikilinks]]` are intentional and create navigable paths
- Tags (`#verified`, `#corroborated`, `#single_source`, `#speculative`) indicate claim strength
- Investigation threads in `04_investigation_threads/` are designed as starting points

---

## Confidence Levels

When making or assessing claims, use these levels:

| Level | Tag | Meaning |
|-------|-----|---------|
| 5 | `#verified` | Confirmed by official records, FOIA, or sworn testimony |
| 4 | `#corroborated` | Multiple independent sources agree |
| 3 | `#plausible` | Single credible source + consistent with known patterns |
| 2 | `#single_source` | One source, unverified but not contradicted |
| 1 | `#speculative` | Inference, pattern-matching, or anonymous claims |

---

## Rules for Contributing Analysis

1. Every claim must link to at least one source (Gerb video, document, or external reference)
2. Every entity mention should be a `[[wikilink]]` to enable graph traversal
3. New cross-correlations should be filed in `03_cross_correlations/`
4. New investigation leads go in `04_investigation_threads/`
5. When you find a gap or contradiction, add it to `08_gap_analysis/`
6. Never remove data, only add. Flag disputed claims with `#disputed`

---

## Upstream Source

This vault is built on research from **UAP Gerb** ([@UAPGerb](https://youtube.com/@UAPGerb)). The original Obsidian vault and transcripts are maintained at:

**[github.com/DuelingGroks/UAP-Gerb-Video-Database](https://github.com/DuelingGroks/UAP-Gerb-Video-Database)**

This vault adds analytical cross-correlation layers. It does not duplicate the original data. Files in `10_source_gerb_links/` map back to the original corpus.
