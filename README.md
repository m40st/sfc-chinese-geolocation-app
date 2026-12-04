# SFC 中国語フレーズ学習アプリ

慶應義塾大学SFCキャンパスの場所と連動した、中国語フレーズ・語彙の自習アプリです。  
宮本研究会B2の研究プロジェクト用プロトタイプとして開発中（目標：v1.0 研究発表版）。

---

## バージョン構成

| バージョン | ファイル | ブランチ | URL | 状態 |
|-----------|---------|---------|-----|------|
| 手動選択版（実験群） | `index.html` | `main` | [sfc-chinese-geolocation.netlify.app](https://sfc-chinese-geolocation.netlify.app/) | ✅ 本番稼働中 |
| 対照群版（位置情報なし） | `sfc_control.html` | `main` | [sfc-chinese-geolocation.netlify.app/sfc_control.html](https://sfc-chinese-geolocation.netlify.app/sfc_control.html) | ✅ 本番稼働中 |
| GPS自動検出版 | `gps.html` | `gps-dev` | — | 🚧 開発中 |

---

## 研究実験の概要（2026年度 宮本研究会B2）

### 被験者間デザイン（between-subjects design）

| 群 | アプリ | 操作変数 |
|----|--------|---------|
| 実験群 | `index.html`（手動選択版） | 自分がいる建物を選んで学習 → **位置情報あり** |
| 対照群 | `sfc_control.html` | ランダム10セクションで学習 → **位置情報なし** |

- **事前・事後テスト**：同一のGoogleフォームアンケートを使用
- **データ収集期間**：2026年12月1日〜2027年1月17日
- **参加者数**：約7名
- **参加者ID形式**：イニシャル＋誕生月（例：`YH11` = 山田花子・11月生まれ）

---

## 各バージョンの主な機能

### 手動選択版（実験群）／`index.html`

- 建物選択画面（バス停・図書館・食堂・講義棟など）
- 建物ごとのフレーズ・語彙リスト、ブックマーク機能
- 苦手フレーズ・ブックマーク練習セッション
- Web Speech API（`zh-CN`）による発音練習・自動採点
- LocalStorageによる学習履歴管理
- GAS（Google Apps Script）ログ収集

### 対照群版／`sfc_control.html`

- 全フレーズをシャッフルし、均等な10セクションに分割して出題（場所情報をマスク）
- ホーム画面でセクション一覧・進捗バーを表示
- 練習中にホームボタンで任意のセクションへ戻ることが可能
- Web Speech API（`zh-CN`）による発音練習・自動採点
- LocalStorageによる参加者ID・セクション完了状態の管理
- GAS（Google Apps Script）ログ収集

---

## 技術構成

| 要素 | 内容 |
|------|------|
| フロントエンド | Vanilla HTML / CSS / JavaScript（フレームワークなし） |
| 音声認識 | Web Speech API（`zh-CN`） |
| フォント | Noto Sans JP（Google Fonts） |
| ホスティング | Netlify（GitHub連携、`main`ブランチへのpushで自動デプロイ） |
| ローカルストレージ | 参加者ID・セクション完了状態・ブックマーク・学習履歴 |
| ログ収集 | Google Apps Script（GAS）→ Googleスプレッドシート、`fetch()` POSTで送信 |

---

## ロードマップ

### Phase 1（完了）
- [x] GPS/QZSS位置情報検出
- [x] 建物ジオフェンシング
- [x] フレーズ表示・Web Speech API発音練習
- [x] SVGキャンパスマップ
- [x] Netlify CI/CD

### Phase 2（完了）
- [x] 手動選択版リリース（`index.html`）
- [x] 対照群アプリ開発・デプロイ（`sfc_control.html`）
- [x] 参加者ID管理（LocalStorage）
- [x] GASログ収集連携
- [x] フレーズシャッフルによる位置バイアス除去

### Phase 3（予定）
- [ ] GPS版精度改善・手動版との統合
- [ ] 学習履歴の可視化
- [ ] CLT・TBLTに基づくフレーズシナリオ拡充

---

## 対応建物（キャンパスロケーション）

バス停 / 図書館・メディアセンター / 食堂（δ館） / 講義棟（Ω・Λ・ε） / 事務棟（μ館） / 研究棟（α・σ・τ） / 体育館 / 池周辺

---

## 開発背景

慶應義塾大学SFC 宮本研究会の外国語教育・AI教材研究プロジェクトとして個人開発。  
場所に紐づけた中国語学習が記憶定着に与える効果を、被験者間デザインで検証中。

---

## ライセンス

MIT License
