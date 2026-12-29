---
okf_version: "0.3"
title: "nanai Ukagaka Dev Knowledge Vault Index"
description: "Master OKF v0.3 index for nanai-ukagaka-dev-knowledge covering nam (nanai-android-mascot), nanai-ghost, nanai-qtgaka, Android Web-wrapper PoCs, and SSP compatibility verification workflows."
---

# 🗂️ Master Index

Welcome to **`nanai-ukagaka-dev-knowledge`**, an **Open Knowledge Format (OKF v0.3)** developer knowledge base for the `nam` (`nanai-android-mascot`), `nanai-ghost`, and experimental Ukagaka baseware expansion lines.

For general Ukagaka primary specifications, resource catalogs (`UKG-01`–`UKG-08`), and ecosystem-wide knowledge, see the companion repository **[nanai-ukagaka-knowledge](https://github.com/nanaisisi/nanai-ukagaka-knowledge)**.

---

## 💡 Architecture Concepts (`wiki/concepts/`)

| Concept | Domain | Key Architecture / Standard |
| :--- | :--- | :--- |
| [nam & nanai-ghost Ecosystem Architecture](wiki/concepts/nam-and-ghost-ecosystem-architecture.md) | `concept/architecture` | `nam` × `nanai-ghost` の 2 リポジトリ連携、SHIORI 3 経路統合、3 層仕様ガバナンス、視覚・座標不変条件。 |

---

## 🏢 Project Entities (`wiki/entities/`)

| Entity | Category | Key Description |
| :--- | :--- | :--- |
| [nanai-android-mascot (nam)](wiki/entities/nanai-android-mascot.md) | `entity/project` | Rust + Tauri v2 + WASM の Windows First / Android 互換ベースウェア `nam` 本体および Scoop 配布バケットの構成・設計不変条件。 |
| [nanai-ghost](wiki/entities/nanai-ghost.md) | `entity/content` | SSP・`nam` 互換リファレンスゴースト（`mock_nanai`）・`simple2000` モジュラーシェル群・`Bad Apple!!` ベンチマーク資産。 |

---

## 🔬 Design Plans & Verification Maps (`wiki/synthesis/`)

| Synthesis Document | Focus | Highlights |
| :--- | :--- | :--- |
| [nam & nanai-ghost Spec Reference & Verification Map](wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md) | `synthesis/verification` | `nam` と `nanai-ghost` の SSP 互換実装・検証チェックリスト、`doc-nam-spec` / `doc-ssp-inferred-spec` 運用フロー。 |
| [Ukagaka Baseware Expansion Plan](wiki/synthesis/ukagaka-baseware-expansion-plan.md) | `synthesis/planning` | 主力 `nam` ＋組み込み厳密 C（`nanai-qtgaka`）＋Android Web ラッパー（`Engawa` / `Ikagaka`）の 4 ライン拡張・比較計画。 |
| [nanai-qtgaka Phase 0 Strict-C Design](wiki/synthesis/nanai-qtgaka-phase0-design.md) | `synthesis/design` | 車両・航空機級 QM/DAL-E 非干渉境界、MISRA C / Power of 10 規約、C11 ABI ヘッダ骨格、極薄 Qt 6 アダプタ設計。 |
| [Android Web-Wrapper Baseware Phase 0 Design](wiki/synthesis/nanai-android-web-wrappers-phase0-design.md) | `synthesis/design` | `Engawa` / `Ikagaka` 上流ライセンス監査、最小 Kotlin 透過 WebView オーバーレイ外殻（`WebViewAssetLoader` / SAF / タッチ貫通）設計と APK 実測。 |
| [mock_nanai Remake Concept](wiki/synthesis/mock-nanai-remake-concept.md) | `synthesis/design` | 淡々・脱力トーン、非人型テストロボ採用の成り行き、開発バグ実録、4 軸構造トークを備えた `mock_nanai` リメイク構想（`draft`）。 |

---

## 🛠️ Governance & Audit Ledgers

| Ledger | Category | Purpose |
| :--- | :--- | :--- |
| [Vault Teleology & Strategic Anchors](purpose.md) | `meta/teleology` | 収録方針・姉妹リポジトリ境界・継続保守テーマ。 |
| [Wiki Directory Index](wiki/index.md) | `meta/index` | Frontmatter-free OKF v0.3 §8 progressive-disclosure directory index. |
| [Vault Schema & Compiler Protocol](GEMINI.md) | `meta/schema` | OKF v0.3 フロントマター・リンク不変条件。 |
| [Vault Governance Rules](AGENTS.md) | `meta/governance` | 公開境界・編集不変条件・コミット規約。 |
| [License (CC BY 4.0)](LICENSE) | `meta/legal` | 独自記述部分の CC BY 4.0 ライセンス全文。 |
| [Vault Activity Log](log.md) | `meta/audit` | Chronological audit log of repository operations. |
