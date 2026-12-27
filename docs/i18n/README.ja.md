# AI Skills Before 2027 — ビジュアル素材調査＆動画制作ハンドオフキット

> 🌐 **言語 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | **日本語** | [한국어](./README.ko.md)

この公開リポジトリは、英語の YouTube 解説動画 **「4 AI Skills to Learn Before 2027 (So You Don't Fall Behind)」** の制作において、**Grok Bot**（権利確認済みのビジュアル素材リサーチ）と **Claude Code**（16:9 動画の構築・編集）の間をつなぐハンドオフパッケージです。

---

## プロジェクト概要

本動画は、「金曜日にWebサイトを公開する」という古い情報と、「**テストが完了した場合のみ火曜日に公開**」という新しい Slack メッセージが食い違う実践的な業務シナリオを軸に、2027年までに身につけるべき4つの AI スキルを厳密な優先順位で解説します。

1. **プロンプティング（Prompting）** — 質問する前に「役立つ回答の条件」（引用元メッセージ、発言者、日付、意見の食い違いの提示、AI自身に判断させないこと）を定義する。
2. **リサーチ（Research）** — AIが提示したリンク先を実際に開き、料金ページの年払い条件や対象機能の有無を一次情報で確認する。
3. **自動化（Automation）** — 毎週繰り返すコピー＆ペースト作業（フォーム送信 → トリガー → スプレッドシート記録など）を接続し、AIを組み込む前に空欄送信や重複送信のテストを行う。
4. **エージェント（Agents）** *（※最初の3つが機能した後に取り組む最後のステップとして位置付け）* — リンクのない曖昧な指示に対してファイル探索を行わせる際、タスク範囲を限定し、開けなかったファイルがないか人間が必ずレビューする。

---

## リポジトリ構成

```text
.
├── README.md                              # プロジェクト概要およびハンドオフ手順
├── SCRIPT_LOCKED.md                       # 確定済み英語ナレーション原稿（発話約827語）
├── GROK_BOT_ASSET_PROMPT.md               # Grok Bot 用ビジュアル素材調査・権利確認プロンプト
├── CLAUDE_CODE_START_HERE.md              # Claude Code 用動画制作開始プロンプト（コピー用）
├── CLAUDE_CODE_HANDOFF.md                 # ビルド順序、UIコンポーネント仕様、尺見積もり、QA基準
├── SOURCES_AND_RIGHTS.md                  # ライセンス証跡、SHA-256ハッシュ、非アップロード素材一覧
├── asset_manifest.csv                     # 候補素材のメタデータおよび再配布可否マニフェスト
├── shot_asset_map.csv                     # 全22ビート（01–22）のナレーション起点＆演出マップ
└── assets/                                # 公開GitHubでの再配布が確認されたSVGアイコンのみ格納
    ├── icon_calendar_tango_pd.svg         # A01: カレンダーアイコン（パブリックドメイン）
    ├── icon_magnifier_tango_pd.svg        # A02: 虫眼鏡・検索アイコン（パブリックドメイン）
    ├── icon_spreadsheet_tango_pd.svg      # A03: スプレッドシートアイコン（パブリックドメイン）
    ├── icon_document_tango_pd.svg         # A04: ドキュメントアイコン（パブリックドメイン）
    ├── icon_warning_tango_pd.svg          # A05: 警告アイコン（パブリックドメイン）
    ├── icon_message_new_tango_pd.svg      # A06: 新規メッセージアイコン（パブリックドメイン）
    ├── icon_robot_wmf_cc0.svg             # A07: ロボットアイコン（CC0 1.0）
    ├── icon_checkmark_circle_pd.svg       # A08: チェックマークアイコン（パブリックドメイン / CC0）
    └── icon_robot_openmoji_ccbysa4.svg    # A09: OpenMoji ロボットアイコン（CC BY-SA 4.0・要クレジット）
```

### 主要ファイルの説明

- [`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md) — 確定済みの英語ナレーション原稿です。制作者の承認がない限り、話し言葉の文言や順序を変更しないでください。
- [`GROK_BOT_ASSET_PROMPT.md`](../../GROK_BOT_ASSET_PROMPT.md) — 確定原稿とともに Grok Bot に入力するプロンプトです。クリエイティブ方針、厳格な権利確認ルール、全22ビートのビジュアル計画を定義しています。
- [`asset_manifest.csv`](../../asset_manifest.csv) ＆ [`shot_asset_map.csv`](../../shot_asset_map.csv) — 候補素材（`A01`〜`A15`）およびオリジナル図版（`GFX-01`〜`GFX-22`）をビート `01`〜`22` の正確なナレーション冒頭フレーズに対応付けたマニフェストです。
- [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md) — Wikimedia Commons のライセンス検証結果、SHA-256 ハッシュ値、クレジット表記ルール、および公開リポジトリにアップロードしないリンク（`VIDEO_USE_ONLY`、`LINK_ONLY`、`RIGHTS_UNCLEAR`、`REJECTED`）の記録です。
- [`CLAUDE_CODE_HANDOFF.md`](../../CLAUDE_CODE_HANDOFF.md) — デザインシステム、再利用可能なモック UI コンポーネント、正直な尺の見積もり、QA チェック項目をまとめた実装仕様書です。
- [`CLAUDE_CODE_START_HERE.md`](../../CLAUDE_CODE_START_HERE.md) — 素材パッケージが揃った後に Claude Code へ貼り付けて実行するための制作指示プロンプトです。

---

## 正直な動画尺（ランタイム）の見積もり

[`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md) の発話語数は **約827語**（タイトルを含めて840語）です。

- **130〜150 wpm（語/分）** の自然な話す速度では、音声のみで **約5.5〜6.4分** になります。
- ビート切り替え時の自然な間を含めても **約6.0〜6.8分** となり、理想とする 7〜9 分のターゲットより短くなります。
- **編集ルール**: 本編集に入る前に実際の音声トラックの長さを計測して報告してください。**尺を稼ぐための不自然な引き伸ばし（パディング）や無断での原稿書き換えは厳禁**です。

---

## 制作ワークフロー（Grok Bot → Claude Code）

### 1. 素材リサーチと権利フィルタリング（Grok Bot）

1. [`GROK_BOT_ASSET_PROMPT.md`](../../GROK_BOT_ASSET_PROMPT.md) を Grok Bot にコピーし、[`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md) を添付します。
2. すべての候補素材を `REDISTRIBUTABLE`、`VIDEO_USE_ONLY`、`LINK_ONLY`、`RIGHTS_UNCLEAR`、`REJECTED` の5段階に厳密に分類します。
3. 公開 GitHub リポジトリでの生ファイル再配布が許可された `REDISTRIBUTABLE` 素材のみを [`assets/`](../../assets/) に格納します。Pexels などの動画利用限定素材（`VIDEO_USE_ONLY`）を使う場合はローカル環境のみに留め、URL とライセンス条件を記録します。

### 2. 動画ビルドと品質検査（Claude Code）

リサーチ成果物が揃ったら、[`CLAUDE_CODE_START_HERE.md`](../../CLAUDE_CODE_START_HERE.md) の指示文を Claude Code に入力し、[`CLAUDE_CODE_HANDOFF.md`](../../CLAUDE_CODE_HANDOFF.md) の順序で構築します。

1. **16:9 デザインシステム（`1920×1080`）**: スマートフォン画面でも判読できる大きなタイポグラフィ（本文 `48 px` 以上、キーワード `72 px` 以上）、ニュートラルな配色＋条件・警告用のアクセントカラー1色、そして画面隅への **`ILLUSTRATIVE EXAMPLE`**（説明用イメージ）バッジの常時表示を組み込みます。
2. **再利用可能なオリジナル UI コンポーネント（`GFX-01`〜`GFX-22`）**:
   - モックチャットメッセージ（架空の名前を使用、Slack ロゴなし）およびモック共有ドキュメント
   - AI 回答カード＆プロンプトカード
   - 4ステップ進行バー（`Prompting → Research → Automation → Agents`、Agents は「後回し（later）」としてグレー表示）
   - ワークフローノード図（`Form → Trigger → Sheet`）およびスプレッドシートグリッド
   - 「開けなかった（couldn't open）」状態を含むファイル一覧、`DRAFT` スタンプ、`✓` / `⚠` チェックリスト
3. **金曜日／火曜日の反復モチーフ**: カレンダーアイコン（`A01`）を使った2つの日付チップと `"only if testing is done"`（テスト完了時のみ）の条件タグを、ビート `01`、`04`、`06`、`15`、`16` で一貫して登場させます。
4. **全22ビートの組み立てと書き出し**: [`shot_asset_map.csv`](../../shot_asset_map.csv) に従いナレーション順でビート `01`〜`22` を配置します。まず短いタイミング・スタイル確認用サンプルをレンダリングして音声実測尺を報告し、その後 1080p MP4、字幕、編集可能なプロジェクトソース、最終素材・クレジット一覧、QA レポートを出力します。

---

## 検証済み素材とライセンス遵守

### `assets/` 内の再配布可能アイコン一覧

[`assets/`](../../assets/) に格納されている9つの SVG ファイルはすべて、動画内での利用および公開 GitHub リポジトリでの再配布が確認されています（SHA-256 ハッシュと出典 URL の詳細は [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md) を参照）。

| ID | ファイルパス | 作者 / プロジェクト | ライセンス | クレジット表記要件 |
|---|---|---|---|---|
| `A01` | [`assets/icon_calendar_tango_pd.svg`](../../assets/icon_calendar_tango_pd.svg) | Tango Desktop Project (HarJIT 編集) | パブリックドメイン | 不要 |
| `A02` | [`assets/icon_magnifier_tango_pd.svg`](../../assets/icon_magnifier_tango_pd.svg) | Tango Desktop Project | パブリックドメイン | 不要 |
| `A03` | [`assets/icon_spreadsheet_tango_pd.svg`](../../assets/icon_spreadsheet_tango_pd.svg) | Tango Desktop Project | パブリックドメイン | 不要 |
| `A04` | [`assets/icon_document_tango_pd.svg`](../../assets/icon_document_tango_pd.svg) | Tango Desktop Project | パブリックドメイン | 不要 |
| `A05` | [`assets/icon_warning_tango_pd.svg`](../../assets/icon_warning_tango_pd.svg) | Tango Desktop Project | パブリックドメイン | 不要 |
| `A06` | [`assets/icon_message_new_tango_pd.svg`](../../assets/icon_message_new_tango_pd.svg) | Tango Desktop Project | パブリックドメイン | 不要 |
| `A07` | [`assets/icon_robot_wmf_cc0.svg`](../../assets/icon_robot_wmf_cc0.svg) | Bilboq (Wikimedia Commons) | CC0 1.0 | 不要 |
| `A08` | [`assets/icon_checkmark_circle_pd.svg`](../../assets/icon_checkmark_circle_pd.svg) | andrea_S (Openclipart) | パブリックドメイン / CC0 | 不要 |
| `A09` | [`assets/icon_robot_openmoji_ccbysa4.svg`](../../assets/icon_robot_openmoji_ccbysa4.svg) | OpenMoji | CC BY-SA 4.0 | **使用時のみ必須**（改変時は同ライセンス継承） |

> **`A09` 使用時のクレジット表記**: 最終動画で `A09` を使用する場合のみ、画面上または概要欄に以下の表記が必要です。
> `Robot Face by OpenMoji – CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/)`

### 説明用モック画面の誠実性と商標ルール

- **すべて仮定の説明例として明示**: 原稿内の Slack スレッド、Google ドキュメント、AI 回答、上司への報告、料金比較（架空の `"Vendor A"` を使用）、ワークフローテスト、スプレッドシート、エージェントのファイル検索はすべて説明用の架空例です。実際の製品テストや実在の価格比較であるかのように見せてはいけません。
- **ツール名はプレーンテキスト表記**: `Make`、`Zapier`、`n8n` はプレーンテキストの名称のみで表示し、未許諾のブランドロゴの使用や公式推奨の示唆を避けてください。
- **未確認素材の除外**: `A10`〜`A15`（`RIGHTS_UNCLEAR`、`LINK_ONLY`、`REJECTED`、`VIDEO_USE_ONLY`）は公開リポジトリには一切アップロードせず、判断根拠を [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md) に記録しています。
