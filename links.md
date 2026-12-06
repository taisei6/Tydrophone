# External links

- Notion:
  - 関連研究調査（先行研究の調査ガイドラインの正本） https://app.notion.com/p/1730340af35282799064817811910a68
  - Tydrophone 文献台帳（論文の一覧，翻訳・採否） https://app.notion.com/p/84b1a1b622d54543bb0ec765b961de46
  - 全体スケジュール（Tydrophone の予定は「対象」で絞る） https://app.notion.com/p/3ca0340af35281ffa3b0d2188527c1b6
- Google Sheets: 部品表（Tydrophone_BOM） https://docs.google.com/spreadsheets/d/1z2kERnFGIqGa2HafbYFx96HIaVXh_sivuOI_vtKCVZ8/edit
  - AIが読むとき：`curl -sL 'https://docs.google.com/spreadsheets/d/1z2kERnFGIqGa2HafbYFx96HIaVXh_sivuOI_vtKCVZ8/export?format=csv'`（リンクを知っている人は閲覧可にしてあるので、ログインなしで読める）
- Slack: `#R-tydrophone`
- Fusion:
- Data storage:
  - 生データ（動画・音声）の本体：このリポジトリの中（Git の対象外）．置き場所と中身は `2026/DIY_hydrophone/README.md` と `Media/README.md`
  - コピー：Mac の `~/Desktop/Tydrophone_生データ/`（2026-12-06作成，読み取り専用）．リポジトリと同じフォルダ構成で，19ファイル，9.1 GB
    - 中身：`2026/DIY_hydrophone/sources/video_20261007/`（制作の動画8本と完成写真），`Media/Hydrophone_test/`（録音比較の .aif と動画，音声合成版），`Media/Gladys制作/`（早回し動画 v6）
    - 確かめ方：`cd ~/Desktop/Tydrophone_生データ && shasum -a 256 -c SHA256SUMS.txt`
    - 同じ Mac の中のコピーなので，うっかり消した・上書きしたときの備え．Mac の故障・盗難には備えていない
    - 新しい生データを足すときは，`chmod -R u+w` で書き込みを許してから足し，SHA256SUMS.txt を作り直して，`chmod -R a-w` で戻す
- GitHub:
