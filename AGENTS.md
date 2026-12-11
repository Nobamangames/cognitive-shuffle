# AGENTS.md — 認知シャッフル

## プロジェクト
- `index.html` … 本体（オンライン版）。PeerJSで部屋を作り、各自のマイクで声を検知、ホストのブラウザが Gemini Decisions API（gemini-decision-1）で判定する。
- `artifact/index.html` … Claude アーティファクト版（Claudeで判定）。
- GitHub Pages で公開: https://nobamangames.github.io/cognitive-shuffle/
- APIキーはコードに書かない。ホストがブラウザの入力欄に入れるだけ。

## Git運用ルール
- メインPC（Windows）とMac miniの2台で並行作業する。
- Mac miniはmainに直接pushせず、`mac/<作業内容>` ブランチで作業する。
- 作業開始前に `git pull`、区切りごとにcommit、終了時に未push分を残さない。
- コンフリクトは自己判断で上書きせず報告する。
- 秘密情報（APIキー・.env）はコミットしない。コミット前に差分を確認する。

## 進め方（共通ルール）
- 1回の検討が終わったら新しいチャットで受ける。引き継ぎは `tasks/STATUS.md` などのファイルに書く。
- AI間の指示はファイルに書いてコミットし、「○○を読んで進めて」の一行で渡す。
- 「ユーザーの観測」「ファイルの事実」「仮説」「未確認」を分けて書く。再現していない物を「直した」と書かない。
