# Vault Schema & Knowledge Compiler Protocol (`GEMINI.md`)

Welcome to **`nanai-ukagaka-dev-knowledge`**, an **Open Knowledge Format (OKF v0.3)** developer knowledge base for the `nam` (`nanai-android-mascot`), `nanai-ghost`, and experimental Ukagaka baseware expansion lines.

---

## 🏛 Architecture & Layering

1. **`raw/` (Immutable Source Snapshots)**:
   - Point-in-time survey logs, repository audits, and sanitized design absorption notes (`raw/surveys/`).
   - **Never modify or delete** existing files under `raw/`; append new dated snapshots instead.
2. **`wiki/` (Compiled Knowledge Base)**:
   - `wiki/concepts/`: Cross-repository architecture models and invariants.
   - `wiki/entities/`: Project dossiers (`nam`, `nanai-ghost`, etc.).
   - `wiki/synthesis/`: Multi-line expansion plans, Phase 0 design specifications, and SSP compatibility verification maps.
3. **Navigation & Audit**:
   - `index.md`: Master index declaring `okf_version: "0.3"`.
   - `wiki/index.md`: Frontmatter-free OKF v0.3 §8 progressive-disclosure directory index.
   - `log.md`: Chronological audit log (no frontmatter, `## YYYY-MM-DD` newest-first per OKF v0.3 §9).

---

## 📐 OKF v0.3 Frontmatter Standard

Every note under `wiki/` (except `wiki/index.md`) must include valid OKF v0.3 YAML frontmatter:

```yaml
---
title: "Note Title"
type: concept | entity | synthesis
description: "One-sentence summary of this note."
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
tags:
  - ukagaka/baseware
status: draft # draft | stable | deprecated
sources:
  - id: source-slug
    resource: "/raw/surveys/2026-12-29-nam-ecosystem-and-baseware-plans-absorption.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "YYYY-MM-DDTHH:MM:SSZ"
aliases: []
---
```

> **Trust-Tier Integrity (OKF v0.3 §5.3)**: Omit `verified:` on agent-authored notes until explicit human review.

---

## 🔗 Linking & Markdown Rules

- Use **OKF v0.3 relative Markdown links** (`[Label](../concepts/target.md)`) for notes inside this repository. Never write local absolute paths.
- Link to general Ukagaka catalog/spec notes in the companion repository via `https://github.com/nanaisisi/nanai-ukagaka-knowledge/blob/main/...`.
- Use bundle-root paths starting with `/` for OKF frontmatter path fields (`sources[].resource`, `x-kc-*`, `superseded_by`).
- Never use `<br>` or other inline HTML tags inside Markdown tables.
