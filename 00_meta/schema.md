# Schema Definition

Standard formats for creating new entries in this vault. Follow these schemas to ensure consistency and machine-readability.

---

## Entity Profile Schema

Used for entries in `02_entity_maps/` (people, organizations, programs, locations).

```markdown
# [Entity Name]

## Type
[Person | Organization | Program | Location | Document]

## Aliases
[Alternative names, abbreviations]

## Summary
[1-2 sentence description]

## Connections
- [[Entity 1]] -- [relationship description]
- [[Entity 2]] -- [relationship description]

## Role in UAP Context
[What this entity allegedly does/did in relation to the legacy program]

## Evidence
[What documentation or testimony supports claims about this entity]

## Confidence
[#verified | #corroborated | #plausible | #single_source | #speculative]

## Source
[Gerb video #, podcast, document, or external reference]

## Tags
[relevant tags]
```

---

## Cross-Correlation Schema

Used for entries in `03_cross_correlations/`.

```markdown
## CORRELATION [N]: [Title]

### Entities Connected
[[Entity 1]] + [[Entity 2]] + [[Entity 3]]

### The Connection
[Describe what links these entities in a non-obvious way]

### Confidence
[tag]

### Investigation Path
[[THREAD_name]]

### Source
[Gerb video, document, or analytical derivation]
```

---

## Investigation Thread Schema

Used for entries in `04_investigation_threads/`.

```markdown
## THREAD [N]: [Title]
**ID:** THREAD_[snake_case_name]
**Priority:** [VERY HIGH | HIGH | MEDIUM | LOW]
**Type:** [Material evidence | Organizational | Financial | Technology | Facility | Military unit]

### What We Know
[Bullet list of established facts and claims]

### What Is Missing
[Bullet list of specific gaps]

### Concrete Next Steps
[Numbered list of actionable steps: FOIA targets, witness leads, document trails]

### Cross-References
[Links to relevant vault files]
```

---

## Gap Entry Schema

Used for entries in `08_gap_analysis/`.

```markdown
### GAP [N]: [Title]
- **The problem:** [What is missing or contradictory]
- **Why it matters:** [Impact on overall analysis]
- **What would close it:** [Specific evidence or testimony needed]
- **Closest leads:** [Any partial progress toward closing this gap]
```

---

## Tags Reference

### Confidence Tags
`#verified` `#corroborated` `#plausible` `#single_source` `#speculative` `#disputed`

### Domain Tags
`#crash_retrieval` `#reverse_engineering` `#secrecy` `#financial` `#legal` `#military`
`#contractor` `#nuclear` `#underwater` `#underground` `#whistleblower` `#congressional`

### Entity Type Tags
`#person` `#organization` `#program` `#location` `#document` `#evidence`

---

## Tags
#meta #schema #methodology #contributing
