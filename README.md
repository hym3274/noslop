# noslop

AIが生成しがちな「枠だらけ・装飾過多」なUIを、余白・面差・タイポグラフィを活かした静かでモダンなUIへ整えるためのエージェントスキルです。

本スキルは Damir Sokolovsky ([@heydamir](https://x.com/heydamir)) 氏による **[unslop](https://heydamir.design/unslop)**（CC BY 4.0）をベースにした改変版です。

## 元の `unslop` からの主な変更点

元の `unslop` の9パス構成・コピー改善・デザインディレクションの思想をそのまま引き継ぎつつ、現代的なプロダクトUIに合わせて**境界線（ボーダー）まわりのルール**を強化しています。

- **Borderless by default**：グルーピングの優先順位を「余白 → 背景の面差（Surface step）→ 単一の仕切り線（Divider）→ 最後の手段として4辺ボーダー」に明確化
- **枠の多段ネスト禁止（No box-in-box）**：枠付きカードの中に枠付き行や枠付きチャートを入れ子にする構造をスロップ兆候として禁止
- **フルブリード優先**：アプリ・ダッシュボード・クリエイティブツールでは丸角カードの縦積みより、連続した作業面＋面差／仕切り線を優先
- **Ghost / Surface-only ボタン**：ツールバーや高密度コントロールでは普段枠を置かない Ghost ボタン、Secondary は枠なし面差（Surface-only）を標準化
- **キーキャップ・ピルの乱用防止**：マウス操作ガイドをキーキャップで並べない・カテゴリタグや数値を枠付きピルにしないルールを追加
- **第2世代AIスロップの禁止**：紫ネオンを抜いたあとにAIが逃げ込みがちな「ベージュ紙＋朱色の手癖」「`01〜04`均等番号リスト」「見出し上の英語中黒キッカー」「ポエム調2行見出し」を禁止
- **画像・サムネイルの境界処理**：外枠カードを使わない一覧で背景に溶けるサムネイルには画像内側のみの極薄1pxリング（`inset 0 0 0 1px`）、スタジオ写真は背景色同化＋ソフトマスクで自然に馴染ませる指針を追加

## 導入方法

### Codex
```bash
git clone https://github.com/hym3274/noslop.git ~/.codex/skills/noslop
```
チャット内で `$noslop` と指定して使います。

### Gemini / Antigravity
```bash
git clone https://github.com/hym3274/noslop.git ~/.gemini/config/skills/noslop
```

### Claude Code / その他エージェント
お使いのツールの `skills/noslop` ディレクトリへ clone してください。

## 構成

- `SKILL.md` — スキル本体（ディレクション設定・9パス・チェックリスト）
- `agents/openai.yaml` — Codex / OpenAI 系エージェント向けメタデータ
- `references/` — スロップ兆候一覧（`signs.md`）、トークン（`tokens.md`）、日本語/CJK・RTL・ビジュアル・エフェクト指針
- `scripts/` — スナップショット・ストーリー動画生成スクリプト

## Credit & License

This skill is adapted from **unslop** created by **Damir Sokolovsky** ([@heydamir](https://x.com/heydamir) / [heydamir.design/unslop](https://heydamir.design/unslop)).

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Keep attribution to the original author in any copy or adaptation.
