# `nanai-ukagaka-dev-knowledge`

自作の伺か互換ベースウェア・ゴースト・派生検証ライン（`nanai-android-mascot` / `nam`・`nanai-ghost`・`nanai-qtgaka`・Android Web ラッパー PoC 等）に関する設計ドキュメント・アーキテクチャ・仕様適合マップ・検証計画を集約する、**Obsidian Vault 対応・Open Knowledge Format (OKF v0.3) 準拠**の開発者向けナレッジベースです。

汎用的な伺かエコシステム一次仕様・資料目録（`UKG-01`〜`UKG-08`）は姉妹リポジトリ **[nanai-ukagaka-knowledge](https://github.com/nanaisisi/nanai-ukagaka-knowledge)** へ分離して保守しています。

## Obsidian で開く（推奨）

1. 本リポジトリをクローン（または ZIP ダウンロードして展開）します。
   ```bash
   git clone https://github.com/nanaisisi/nanai-ukagaka-dev-knowledge.git
   ```
2. **Obsidian** を起動し、**「フォルダを保管庫として開く（Open folder as vault）」** から展開したフォルダを選択します。
3. [index.md](index.md) を起点に各プロジェクトの設計・検証ノートを辿り、グラフビュー（`Ctrl+G`）で `nam`・`nanai-ghost`・派生ライン間の関係を俯瞰できます。

> **Obsidian からの編集時のヒント**: `.obsidian/` は `.gitignore` で除外されています。ノートを編集する場合は、OKF v0.3 の相対 Markdown リンク形式を保つため **設定 → ファイルとリンク →「Wikilink を使用」をオフ** にしておくことを推奨します。

## 姉妹リポジトリとの役割分担

| Repository | Scope | Role |
| :--- | :--- | :--- |
| **[nanai-ukagaka-knowledge](https://github.com/nanaisisi/nanai-ukagaka-knowledge)** | 汎用伺か資料目録・一次仕様・共通知識（`UKG-01`〜`UKG-08`） | エコシステム共通の地図・リンク死活・互換落とし穴・汎用 IPC 設計 |
| **`nanai-ukagaka-dev-knowledge`（本リポジトリ）** | `nam` / `nanai-ghost` / 派生 PoC ラインの開発設計・計画 | 自作ベースウェア・ゴースト群のアーキテクチャ・Phase 0 設計・仕様適合運用 |
| **[doc-nam-spec](https://github.com/nanaisisi/doc-nam-spec)** | `nam` 独自仕様ミラー（`main` リリース版 / `dev` 開発版） | `nam` 固有の拡張・挙動仕様のバージョン別ミラー |
| **[doc-ssp-inferred-spec](https://github.com/nanaisisi/doc-ssp-inferred-spec)** | 非公式 SSP 実機推測メモ | 公式 `ukadoc-spec` / `ukadoc-ssp` 未記載挙動の実機検証メモ |

## クイックナビゲーション

- **Vault マスターインデックス**: [Master Index](index.md) / [Wiki Directory Index](wiki/index.md)
- **プロジェクト・エンティティ**: [nanai-android-mascot (`nam`)](wiki/entities/nanai-android-mascot.md) / [nanai-ghost](wiki/entities/nanai-ghost.md)
- **アーキテクチャ概念**: [nam & nanai-ghost Ecosystem Architecture](wiki/concepts/nam-and-ghost-ecosystem-architecture.md)
- **仕様適合・拡張計画**:
  - [nam & nanai-ghost Spec Reference & Verification Map](wiki/synthesis/nam-and-nanai-ghost-spec-reference-map.md)
  - [Ukagaka Baseware Expansion Plan](wiki/synthesis/ukagaka-baseware-expansion-plan.md)
  - [nanai-qtgaka Phase 0 Strict-C Design](wiki/synthesis/nanai-qtgaka-phase0-design.md)
  - [Android Web-Wrapper Baseware Phase 0 Design](wiki/synthesis/nanai-android-web-wrappers-phase0-design.md)
- **ガバナンス・運用規約**: [purpose.md](purpose.md) / [GEMINI.md](GEMINI.md) / [AGENTS.md](AGENTS.md) / [log.md](log.md)

## ライセンス

- 本リポジトリ独自の記述・設計文書は [クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)（全文は [LICENSE](LICENSE)）のもとで提供します。
- 参照先の上流仕様（UKADOC 等）や外部リポジトリには、それぞれの権利者・ライセンス条件が適用されます。
