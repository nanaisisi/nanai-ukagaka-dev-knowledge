---
title: "Vault Teleology & Strategic Anchors"
type: meta
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - meta/teleology
  - ukagaka/development
status: stable
---

# Vault Teleology & Strategic Anchors

本 Vault（`nanai-ukagaka-dev-knowledge`）は、`nanai-android-mascot`（`nam`）・`nanai-ghost` および派生検証ライン（`nanai-qtgaka`・Android Web ラッパー PoC 等）の開発設計・アーキテクチャ不変条件・仕様適合マップ・ベンチマーク計画を集約管理するための公開開発ナレッジベースである。

## Separation from `nanai-ukagaka-knowledge`

汎用的な伺かエコシステムの一次仕様目録・ベースウェア/SHIORI/ツール目録・歴史資料・共通互換罠は姉妹リポジトリ **[nanai-ukagaka-knowledge](https://github.com/nanaisisi/nanai-ukagaka-knowledge)** へ分離している。本リポジトリでは自作プロジェクト固有の設計判断・検証計画・実測比較に集中することで、両リポジトリの役割と保守サイクルを明確に保つ。

## Core Objectives

1. **複数リポジトリを跨ぐ設計の一元把握**: `nam`・`nanai-ghost`・`doc-nam-spec`・`doc-ssp-inferred-spec`・派生検証ライン間の責務境界と知見還流ルートを明文化する。
2. **仕様適合と検証計画の継続記録**: UKADOC 一次仕様（`UKG-01`〜`UKG-08`）と自作実装の対応付け、Phase 0〜Phase 3 のマイルストーン・ベンチマーク基準を管理する。
3. **公開境界の厳格維持**: Private 開発中のプロトタイプラインを含め、ローカル絶対パス・実機端末識別子・非公開 URL・認証情報を除外し、一般技術設計・検証知見のみを公開する。
