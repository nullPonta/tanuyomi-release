# 🍃 Tanuyomi（たぬヨミ）- Official Releases

<p align="center">
  🌐 <a href="./README.md">English</a> | <strong>日本語</strong>
</p>

<p align="center">
  <strong>開けば、そこにあなたの書斎がある。</strong><br>
  PCの大容量漫画・書籍・動画・PDFを、同一Wi-Fi内のスマホ・タブレット・PC・VRヘッドセットのブラウザからサクサク鑑賞できる自前ホスト型メディアサーバー
</p>

<p align="center">
  <a href="https://github.com/nullPonta/tanuyomi-release/releases"><img src="https://img.shields.io/github/v/release/nullPonta/tanuyomi-release?include_prereleases&label=Latest%20Release&color=2ea44f" alt="Latest Release"></a>
  <a href="https://nullponta.github.io/tanuyomi-website/"><img src="https://img.shields.io/badge/Website-Live-brightgreen" alt="Official Website"></a>
  <a href="https://ci-en.net/creator/40053"><img src="https://img.shields.io/badge/Ci--en-Official%20Creator-orange" alt="Ci-en"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-blue" alt="Platform">
</p>

---

## 📌 公式リンク

- 🌐 **公式Webサイト (LP)**: [https://nullponta.github.io/tanuyomi-website/](https://nullponta.github.io/tanuyomi-website/)
- 📦 **最新版ダウンロード (Releases)**: [https://github.com/nullPonta/tanuyomi-release/releases](https://github.com/nullPonta/tanuyomi-release/releases)
- 📜 **全バージョン更新履歴 (Changelog)**: [https://github.com/nullPonta/tanuyomi-release/releases](https://github.com/nullPonta/tanuyomi-release/releases)
- 🍃 **Ci-en 公式ページ（開発日誌・お知らせ）**: [https://ci-en.net/creator/40053](https://ci-en.net/creator/40053)
- 🐛 **不具合報告・機能要望 (Issues)**: [https://github.com/nullPonta/tanuyomi-release/issues](https://github.com/nullPonta/tanuyomi-release/issues)

---

## 📖 Tanuyomi（たぬヨミ）とは？

Tanuyomi は、PC や自宅サーバーに保存してある自炊漫画・書籍（ZIP / CBZ / PDF）や動画ファイルを、同一 Wi-Fi 内のスマートフォン・タブレット・PC・Meta Quest などの VR ヘッドセットの標準ブラウザから超高速・快適に閲覧・ストリーミング再生できる**自前ホスト型のメディアサーバー**です。

面倒なインストール作業や外部データベースの準備は一切不要。ZIP / tar.gz を展開して実行するだけで、すぐにお手元のコレクションをお気に入りの端末から楽しめます。

### ✨ 主な機能と特徴

- **📖 快適な見開き漫画・書籍ビューワー**:
  - ZIP / CBZ / PDF / 各種画像（WebP, AVIF, BPG, PNG, JPG, GIF 等）の直接閲覧に対応（書庫の事前解凍は不要）。
  - 右開き・左開き・見開き合成表示に対応。表紙の単ページ判定や見開きズレ補正を自動処理。
  - スマホのタッチスワイプや PC のキーボードショートカット（`F` で全画面、`R` で 90° 回転、`L` で一覧ドロワー等）で軽快に操作。
  - サムネイル一覧ドロワーから目的のページへ瞬時にジャンプ。PWA 対応。
- **🎬 100コマシーンシーク＆オンデマンド HLS 対応動画プレイヤー**:
  - 動画から 100 枚のシーンサムネイルを自動生成。シークバーと連動したプレビューで、見たい場面を瞬時に発見。
  - MP4 / WebM / MKV 等の通常再生に加え、ブラウザ非対応形式（AVI / FLV / WMV / MPEG / TS / MOV 等）や非互換コーデックを同梱 FFmpeg によるオンデマンド HLS ストリーミングで再生（ハードウェアエンコード優先・ソフトウェア自動フォールバック）。
  - 複数音声トラックの切り替え、速度変更（0.5x 〜 2.0x）、全画面再生、キーボード操作に対応。
- **💻 デスクトップGUIコントロールパネル＆簡単接続**:
  - サーバーの起動・停止、LAN 内アクセス用 IP アドレス、ポート番号（既定: `5005`）をグラフィカルに表示。
  - **「スマホ接続用 QR コード」** と mDNS（`tanuyomi.local`）を標準搭載。スマホ・タブレットのカメラでかざすだけで即座に接続可能。
  - Meta Quest などの VR ヘッドセットの標準ブラウザからも、専用アプリ・ケーブル不要で大画面閲覧に対応。
  - サーバー / NAS 向けに `--headless` / `--no-gui` モードも用意。
- **📁 Webファイラー＆バックグラウンド処理**:
  - Web 画面からフォルダ作成・ファイル名変更・整理が可能。
  - PDF から高画質画像を抽出して ZIP 書庫へ変換、書庫内画像の一括 WebP 変換、動画圧縮・範囲切り出しを負荷制御付きバックグラウンドジョブとして安全に実行。
- **🔒 家庭内LAN向けセキュリティ＆多言語UI**:
  - パスワード認証、ログイン試行レート制限、ローカル端末承認機能を設定画面から有効化可能（完全ローカル完結、アカウント登録・テレメトリなし）。
  - 日本語 / 英語 / 簡体字中国語の 3 言語 UI に対応。
- **🚀 完全自己完結・ポータブル**:
  - Windows 版は FFmpeg / Poppler / libbpg / SQLite を全同梱しており、追加の外部ツール導入は一切不要。
  - Linux 版（x64 / ARM64）も FFmpeg を同梱済み（PDF 表示時のみ `poppler-utils` を導入）。
  - レジストリを変更せず、フォルダ移動や USB メモリ等での持ち運びも自由です。
- **⚡ 超高速＆省リソース**:
  - .NET 10 + ASP.NET Core Blazor Server + SQLite WAL による超高速レスポンスと省メモリ設計。
- **🔄 アプリ内ワンクリック自動アップデート**:
  - 新バージョンが公開されると、設定画面からワンクリックで最新版へ安全に更新・再起動できます。

---

## 📦 配布パッケージ一覧

お使いの OS・環境に合わせて、[リリース一覧ページ](https://github.com/nullPonta/tanuyomi-release/releases) よりダウンロードしてください。

| パッケージ名                                | 対象環境                             | サイズ目安 | 特徴・必要環境                                                                                     |
| :------------------------------------------ | :----------------------------------- | :--------- | :------------------------------------------------------------------------------------------------- |
| **`tanuyomi-<version>-win-x64.zip`**        | **Windows 10 / 11 (64-bit)**         | 約 149 MB  | **【推奨】** FFmpeg / Poppler / libbpg / SQLite を全同梱。解凍するだけで即座に動作する完全ポータブル版 |
| **`tanuyomi-<version>-osx-arm64.tar.gz`**   | **macOS (Apple Silicon: M1〜M4)**    | 約 80 MB   | Homebrew からツールを利用（`brew install ffmpeg poppler`）                                         |
| **`tanuyomi-<version>-linux-x64.tar.gz`**   | **Linux x64 (Ubuntu / Debian 等)**   | 約 151 MB  | **FFmpeg 同梱済み**（PDF 表示時は `poppler-utils` を導入）                                         |
| **`tanuyomi-<version>-linux-arm64.tar.gz`** | **Linux ARM64 (Raspberry Pi 4/5 等)** | 約 140 MB | **FFmpeg 同梱済み**（PDF 表示時は `poppler-utils` を導入）                                         |

> [!TIP]
> アプリの更新メタデータファイル `version.json` は、アプリ内自動アップデート機能（`AppUpdateService`）が自動参照するためのファイルです。通常の手動インストールではダウンロード不要です。

---

## 🚀 クイックスタート

### 1. ダウンロードと展開
1. [Releases の一覧ページ](https://github.com/nullPonta/tanuyomi-release/releases) から、お使いの OS に合ったアーカイブ（Windows なら `*-win-x64.zip`）をダウンロードします。
2. 任意の作業フォルダ（例: `C:\Tools\Tanuyomi\` やデスクトップ）に展開します。
   - ※`C:\Program Files\` などの管理者権限が必要なフォルダは避けてください（同フォルダ内の `workingData/` に設定やキャッシュを保存するため）。

### 2. 起動
- **Windows**: 展開したフォルダ内の **`tanuyomi.exe`** をダブルクリックして実行します（GUI コントロールパネルが立ち上がります）。
- **macOS / Linux**: ターミナルで展開ディレクトリに移動し、必要に応じて実行権限を付与して起動します。
  ```bash
  chmod +x ./tanuyomi
  ./tanuyomi
  ```
  GUI を使用しないサーバー・NAS 環境では `--headless`（または `--no-gui`）を付けて起動できます。
  ```bash
  ./tanuyomi --headless
  ```

### 3. PC のブラウザで利用開始
- 自動的にブラウザが立ち上がるか、またはブラウザを開いて `http://localhost:5005` にアクセスします。
- 画面上部の「設定」（または初回起動ダイアログ）から、漫画や動画が保存されているフォルダを**「基準フォルダ」**として追加してください。サムネイルの自動生成が始まり、すぐに鑑賞できます。

### 4. スマホ・タブレット・VRヘッドセットからアクセス
1. スマホ・タブレット・VR ヘッドセット（Meta Quest 等）を、PC と同じ自宅の Wi-Fi（LAN）に接続します。
2. Windows の GUI パネルに表示されている **「スマホ接続用 QR コード」** をカメラで読み取るか、画面に表示されたローカル URL（例: `http://tanuyomi.local:5005` / `http://192.168.x.x:5005`）をブラウザに入力します。
3. 専用アプリのインストールは不要です。Safari・Chrome・VR 内蔵ブラウザなどからすぐにライブラリが開きます！

---

## 🔄 アップデート方法

### 方法A: アプリ内自動アップデート（推奨）
1. Tanuyomi の画面右上または「設定」→「保守・詳細」の **「更新を確認」** をクリックします。
2. 新バージョンが検知されたら **「今すぐアップデート」** をクリックします。
3. 自動的に安全なダウンロード・検証・ファイル置換・再起動が行われます。

### 方法B: 手動上書きアップデート
1. 実行中の Tanuyomi を停止します（GUI ウィンドウを閉じるか、Web 画面の「設定」→「一般」→「🛑 サーバーを停止」）。
2. 新しいバージョンの ZIP / tar.gz を展開し、既存のフォルダへ上書きコピーします。
   - 設定・お気に入り・読書履歴（`workingData/tanuyomi.db`）やサムネイルキャッシュはそのまま自動で引き継がれます。
3. 再度 `tanuyomi.exe`（Linux / macOS は `./tanuyomi`）を起動します。

---

## ⚠️ よくある質問・注意事項 (FAQ)

<details>
<summary><strong>Q. Windows SmartScreen（「WindowsによってPCが保護されました」）が表示されます</strong></summary>

個人開発のフリーウェアのため、高額な商用 EV コードサイニング証明書による署名を行っていません。悪意のあるソフトウェアではありませんのでご安心ください（各リリースの `version.json` および GitHub Release アセットの SHA-256 チェックサムでファイルの整合性を検証できます）。  
**「詳細情報」をクリックし、現れた「実行」ボタンを選択** して起動してください。
</details>

<details>
<summary><strong>Q. スマホやタブレットから接続できません</strong></summary>

以下の点をご確認ください：
1. **Wi-Fi の確認**: PC とスマホが同じルーターの Wi-Fi（LAN）に接続されているか確認してください（ゲスト Wi-Fi 等のプライバシーセパレーター機能が有効な場合は接続できないことがあります）。
2. **Windows ファイアウォール**: 初回起動時に Windows Defender ファイアウォールのダイアログが表示された場合は、「プライベート ネットワーク」にチェックを入れてアクセスを許可してください。
3. **ネットワーク設定**: Tanuyomi の設定画面（`/settings`）で「ネットワーク公開範囲」が「同じネットワーク（LAN）の端末からの接続を許可」になっているかご確認ください。
</details>

<details>
<summary><strong>Q. インターネット経由で外出先からもアクセスできますか？</strong></summary>

Tanuyomi は**家庭内プライベートネットワーク（LAN）での利用を想定**して設計されています。設定画面からパスワード認証・ログイン試行レート制限・ローカル端末承認機能を有効にできますが、ルーターのポート開放（ポートマッピング）によるインターネットへの直接公開は**セキュリティ上大変危険ですので行わないでください**。  
外出先から利用したい場合は、**Tailscale** や **WireGuard** などの安全なメッシュ VPN 経由でアクセスすることを強く推奨します。
</details>

<details>
<summary><strong>Q. macOS / Linux で動画サムネイルや PDF が表示されません</strong></summary>

- **Linux (x64 / ARM64)**: **FFmpeg を同梱済み**のため、動画サムネイル・HLS 再生は追加導入不要で動作します。PDF 表示を利用する場合のみ、パッケージマネージャーから `poppler` を導入してください。
  - **Ubuntu / Debian**: `sudo apt update && sudo apt install -y poppler-utils`
  - **Arch Linux**: `sudo pacman -S poppler`
- **macOS (Apple Silicon)**: FFmpeg・Poppler が別途必要なため、Homebrew から導入してください。
  - **macOS**: `brew install ffmpeg poppler`
</details>

---

## 💬 フィードバック・コミュニティ

バグ報告、新機能のご要望、動作確認のご連絡などはお気軽にどうぞ！

- **不具合報告・改善要望**: [GitHub Issues](https://github.com/nullPonta/tanuyomi-release/issues)
- **開発進捗・お問い合わせ**: [Ci-en 公式クリエイターページ](https://ci-en.net/creator/40053)

---

## 📜 ライセンス・クレジット

- **Tanuyomi 本体**:
  - 個人・非商用利用向けの無償ソフトウェア（**フリーウェア / ソースコード非公開・プロプライエタリ**）です。
  - 完全ローカル完結で動作し、アカウント登録やテレメトリ送信はありません。詳細は配布パッケージ同梱の `LICENSE.txt` をご確認ください。
- **同梱・利用サードパーティ OSS**:
  - [FFmpeg](https://ffmpeg.org/) (`LGPL-3.0-or-later`)
  - [Poppler](https://poppler.freedesktop.org/) (`GPL v2/v3`)
  - [libbpg](https://bellard.org/bpg/) (`LGPL v2.1+ / BSD`)
  - [hls.js](https://github.com/video-dev/hls.js/) (`Apache-2.0`)
  - [SQLite](https://www.sqlite.org/) (`Public Domain`)
- 詳細なライセンス一覧と全文は、配布パッケージ内の `licenses` フォルダおよびアプリ内ドキュメント画面（`/docs`）で確認できます。
