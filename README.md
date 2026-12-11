# 認知シャッフル オンライン

ルール: 自分の番（制限3秒）→ VCで単語を言う → Gemini Decisions が「前の単語と関連あるか」を判定 → 次の人。関連あり／重複／時間切れでアウト。

## しくみ
- 各自のブラウザが **自分のマイクだけ** を聞く（Discord と同時に使える）。自分の番の時だけ声を拾い、音声をホストに送る。
- **ホストのブラウザだけ** が Gemini API を呼ぶ（キーは参加者に渡らない）。
  - `gemini-decision-1`（Decisions API）: 関連あり確率・単語として成立するか
  - `gemini-3.5-transcribe`: 画面に出す文字起こし（使えなければ `gemini-3.5-flash-lite` に自動で切り替え）
  - `gemini-3.5-flash-lite`: アウト時のツッコミ（任意）
- 通信は PeerJS（WebRTC）。サーバー不要、HTMLファイル1枚。

## 起動
マイクは https か localhost でないと使えません。
- 手元で試す: `start.bat`（Windows）をダブルクリック → http://localhost:8765/
- 友だちと遊ぶ: `index.html` を https で公開して、全員が同じURLを開く（GitHub Pages / Netlify Drop など）。
  ホストが「部屋を作る」→ 招待リンクを送る → 全員そろったら開始。

## 注意
- ヘッドホン推奨（スピーカーから出た他人の声を拾うと、自分の番で誤反応する）。
- APIキーはコミットしない。ブラウザの入力欄に入れるだけ。
