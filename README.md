# 九九クイズ

- **タイトル**: 九九クイズ
- **スラグ**: 72-multiplication-quiz
- **カテゴリ**: H:education / バケット: playful
- **スコア**: F10 N5 V9 FUN8 R1 = 8.8

## 機能要旨

1〜9 × 1〜9 の全 81 問からランダム出題。10 問 1 セットで挑戦し、正誤判定 + 正解表示。問題ごとの正答 / 誤答回数を localStorage に記録し、誤答数の多い順で「苦手問題ランキング」上位 5 件を表示。

## 使い方

1. 出題された掛け算の答えを入力し「送信」
2. 正解で緑グロー、不正解で赤シェイク（次問へ自動進行）
3. 10 問終了後にスコア表示・「新しいセット開始」で再挑戦
4. 「統計クリア」で苦手問題データをリセット

## localStorage キー

- `multiplication-quiz:stats` — 各問の正誤回数（JSON: `{ "3x7": { correct: n, wrong: m } }`）

## ビジュアル要件

- 配色: emerald-900 / lime-300 ベース・深緑グラデ背景
- 大型数式表示（6xl フォント）
- アニメ: 正解時の緑グロー + 不正解時の赤シェイク

## a11y

- 入力 `aria-label="答えの数値を入力"` + inputmode="numeric"
- 結果領域 `role="status"` `aria-live="polite"`
- 全 button に `aria-label`
- 苦手問題リストも `aria-live="polite"`
- フォーム submit でキーボード操作可

## 外部依存

- Tailwind CDN のみ
- Google Fonts ゼロ・外部 API ゼロ

## 起動方法

`index.html` をブラウザで開くだけ。
