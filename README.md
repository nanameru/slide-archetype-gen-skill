# slide-archetype-gen-skill

ローカルに同梱した**18のデザイン流派（archetype）**から、配色・タイポ・余白・レイアウトの揃ったスライドを生成するエージェントSkill。

**特徴: 外部の実デッキを一切取りに行かない。** SlideLand 等の第三者の公開デッキを実行時に取得・閲覧する仕組み（ポリシー制約の対象）を廃し、エッセンス抽出済み・MIT・タグ付きの同梱定義（`DESIGN.md`）だけでデザイン方針を決める。プロダクトイベント・ローンチ・ピッチ・IR・会社紹介などに使える、ポリシー安全なデザインシステム。

## インストール（Vercel Skills CLI）

```bash
# グローバルに導入
npx skills add nanameru/slide-archetype-gen-skill --skill slide-archetype-gen -g -y --copy

# 中身を確認
npx skills add nanameru/slide-archetype-gen-skill --list
```

導入後、対応エージェント（Claude Code / Codex 等）で「スライドを作って」「デッキ作成」「イベント資料」などと指示すると発火する。

## 使い方の流れ

1. トピックを `mood × docType × industry × color` で照合し、`skills/slide-archetype-gen/archetypes/CATALOG.md` から流派を1つ（多くて2つ）選ぶ。
2. `archetypes/<slug>/DESIGN.md` のデザイントークン（YAMLフロントマター）を**規範値**として読み込み、`sample.html` を構造参考にする。
3. 日本式スライドデザイン原則（`references/`）を下敷きに生成。
4. セルフレビュー1周 → `html2pptx` で編集可能な PowerPoint に書き出す。

## 同梱内容

```
skills/slide-archetype-gen/
  SKILL.md                       ワークフロー本体
  archetypes/
    CATALOG.md                   18流派のタグ索引（用途別クイック選定つき）
    <18 archetypes>/
      DESIGN.md                  デザイントークン（規範値）＋運用ガイド
      sample.html                実装例（構造参考のみ・複製禁止）
  references/
    japanese-slide-principles.md 日本式デザイン原則＋セルフレビューチェックリスト
    japanese-typography.md       和文タイポ基盤CSS（palt詰め組／禁則／和欧混植）
    wairo-palette.md             テイスト別の伝統色パレット集
  scripts/
    scan_real_info.sh            納品前の実在情報スキャン
```

### 18流派

`apple-keynote-minimal` / `data-dashboard-dark` / `editorial-magazine` / `futuristic-ai` / `gamma-card` / `integrated-report` / `japan-ir` / `luxury-premium` / `marketplace-generalist` / `maximalist-gradient` / `mbb-consulting` / `neo-brutalist` / `pitch-deck` / `pop-friendly` / `swiss-international` / `systematic-autolayout` / `trust-saas` / `washei-consulting`

## ポリシー / 固定ルール

- 外部の第三者デッキを WebFetch / ダウンロード / 閲覧しない。参照は同梱の流派定義のみ。
- 参考は**構造とトーンのみ**。文言・図版・ロゴ・固有データの複製は禁止。
- 1920×1080固定・縦軸設計 / border-left装飾禁止 / SVG偽画像禁止 / `<table>`不使用 / アイコンは実SVG（emoji禁止） / 本文に実在社名・商標・実データ禁止（架空）。

## 由来

流派定義は [`slide-design-md`](https://github.com/) コレクション（Google Labs の `DESIGN.md` 形式をスライド向けに拡張、`VoltAgent/awesome-design-md` のスライド版）からエッセンス抽出したもの。外部取得ありの旧Skill `slide-design-guide` の後継。

## ライセンス

MIT
