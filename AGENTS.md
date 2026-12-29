# Vault Governance & Agent Maintenance Rules (`AGENTS.md`)

本リポジトリ（`nanai-ukagaka-dev-knowledge`）は、**Open Knowledge Format (OKF v0.3)** に準拠した公開前提の開発ナレッジベースである。人間および AI エージェントが協調して保守する際の不変条件を定める。OKF スキーマの詳細は [GEMINI.md](GEMINI.md) を参照すること。

## 1. 公開境界とプライバシー保護

- **完全公開前提**: 個人情報、ローカル絶対パス（例: `C:\Users\...` やドライブ直結パス）、認証情報、実機端末の個人識別子、非公開リポジトリの秘密 URL や内部バックログを一切記載しない。
- **相対パスの厳守**: 本リポジトリ内のファイル間リンクはすべて相対 Markdown リンク（OKF v0.3 準拠）を使用する。姉妹リポジトリ（`nanai-ukagaka-knowledge` 等）への参照は GitHub URL を使用する。
- **他者著作物の尊重**: 外部サイト・上流プロジェクト・他者ゴーストの無ライセンス素材や本文を無断転載しない。

## 2. 読み取り手順（Progressive Disclosure）

1. [index.md](index.md) と [purpose.md](purpose.md) を読み、対象プロジェクトとアンカーノートを特定する。
2. プロジェクト概要は `wiki/entities/`、共通アーキテクチャは `wiki/concepts/`、設計書・拡張計画・検証マップは `wiki/synthesis/` を参照する。
3. 一次確認スナップショットが必要な場合のみ `raw/` を参照する。

## 3. 書き込み・編集の不変条件

1. **`raw/` の不変性**: 既存の `raw/` ファイルは改変・削除しない（新規スナップショットの追加のみ許可）。
2. **OKF v0.3 準拠**: `wiki/` の作成・更新時は [GEMINI.md](GEMINI.md) のフロントマター規約・相対 Markdown リンク・`index.md` / `wiki/index.md` 同期・[log.md](log.md) 追記を守る。
3. **Markdown フォーマット規約**: テーブル内で `<br>` 等のインライン HTML タグを使用しない。
4. **信頼ティア保護**: 人間レビュー前のノートに `verified:` を自動付与しない。
5. **破壊操作の禁止**: 既存ノートの削除や履歴書き換え（`git push --force` / `reset --hard`）は所有者の明示承認なしに行わない。

## 4. コミット規約

- 編集前に `git status` を確認し、未コミット作業を上書きしない。
- 意味のある単位でコミットし、AI エージェントが関与した場合は末尾に空行 1 行を挟んで `Co-authored-by:` トレーラーを付与する。
  - 例: `Co-authored-by: Antigravity <noreply@antigravity.google>`
