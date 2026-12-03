# Tydrophone

DIY Hydrophone Project

## 部品リスト

部品の型番、数量、価格、購入先、採用状況は、次のGoogleスプレッドシートで管理しています。

[詳細な部品リスト（Tydrophone_BOM）](https://docs.google.com/spreadsheets/d/1z2kERnFGIqGa2HafbYFx96HIaVXh_sivuOI_vtKCVZ8/edit?usp=sharing)

### 主な部品・機材

| 分類 | 部品・機材 | 型番・仕様 | 用途 |
| --- | --- | --- | --- |
| センサー | ピエゾシリンダー | JLI-PZ001 | 水中の振動を電気信号へ変換 |
| バッファー | P48 Hi-Z Piezo Buffer | P48対応 | ピエゾ素子の高インピーダンス信号を受ける |
| オペアンプ | Texas Instruments OPA1642 | OPA1642AIDR | 低ノイズ信号処理 |
| コネクター | XLRオス／メス | NC3MXX／NC3FXX | バランス接続 |
| ケーブル | BELDEN 8142、MOGAMI 2534 | 2芯／2芯バランス | センサー信号の伝送 |
| 防水・成形材 | レジン、シリコン、銅板、PLA | — | センサー部の封止、保護、筐体製作 |
| 防水材 | 液体ゴム（シリコンとは別のもの） | 未記入 | ピエゾディスクのハイドロフォン：ディスクをポッティングして防水。Gladys：コーティング（塗った部分は未記入） |
| 録音機器 | ZOOM H1essential | 32-bit Float、最大96 kHz | 試験録音・フィールドレコーディング |

> [!NOTE]
> この表には採用済みと検討中の部品が含まれます。最新の採用状況、価格、数量、購入先はGoogleスプレッドシートを参照してください。

## 研究ノートの管理

- 年ごとの研究ノートは `2026/` に置く。`Subproject_template` をコピーしてサブプロジェクトを作る。
- 外部サービス（Notion、Sheets、Slack など）の参照先は `links.md` に記録する。
- AI 向けのルールは `AGENTS.md` と `.cursor/rules/` にある。
