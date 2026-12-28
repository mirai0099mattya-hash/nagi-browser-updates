# 凪 Browser (jp.mirai.nagi) 更新履歴

## v1.31 (versionCode 32) - 2026-12-28
- 一般の許可されたHTTPSサイトでファイル選択後のアップロードがロイロ/Bridge専用判定で取り消される不具合を修正。選択元と戻り先が同一ページ・現行ポリシー・前面タブかを再検証し、内部更新URI等は拒否。
- 前面の許可されたHTTPSページ上の同一オリジンJavaScript確認・入力ダイアログを標準WebView UIで表示。別オリジン、バックグラウンド、プライベート、動画は従来どおり拒否。
- パスワードの自動入力はHTTPS・許可ホストのみ。証明書エラーは必ず中止し理由を表示。ダウンロードの明示Refererを同一HTTPSオリジンのルートのみに限定し、認証URL・クエリを送らない。
- ログイン保持ONの通常タブに限りWeb標準キャッシュを使用（サーバー応答に従う）。非表示タブの広告DOM走査を抑制し、再表示後に復帰。SNS・動画制限、署名・更新、既存のプライベート/非保持モードは維持。
- Java/JS・APK署名・バックアップ互換性の自動テストを実施。実機のパスワード提供元、銀行サイトやカメラ等の個別動作は未検証。

---

## v1.30 (versionCode 31) - 2026-12-28
### 1. YouTube の再生音声を完全英語化（ストリームレベル強制＋切替確定待機）
- **`/youtubei/v1/player` 応答の英語音声専用リライト (`rewritePlayerResponseEnglishOnly`)**:
  - 日本語動画（英語吹き替え／自動吹き替えあり）および多言語英語動画のプレイヤー応答から非英語音声フォーマットおよび日本語音声混在フォールバック（muxed `formats`）を除外し、最適な英語音声トラックを既定（`audioIsDefault = true`）に設定してからプレイヤーへ渡すように強化。
  - プレイヤーが最初から英語音声トラックで再生を開始するため、再生開始直後の日本語音声漏れを防止。
- **切替確定までの無音ロック＆自動再開 (`enforceAudioTrackSelection`)**:
  - 既存プレイヤー上で英語以外のトラックが選択されている場合は英語トラックへ自動切替し、`getAudioTrack()` で英語トラックへの切替が完了するまで無音待機したうえで再生を再開。

### 2. YouTube コメント欄の閉鎖
- **コメント欄の完全非表示＆操作遮断 (`assets/youtube_en.js`)**:
  - モバイル版（`m.youtube.com`）およびデスクトップ版（`www.youtube.com`）のコメント欄、コメントプレビューカード、コメント展開パネルを CSS＋DOM 監視で完全に非表示化。
  - コメント欄を開くクリック操作および `/youtubei/v1/comment/` API 通信も遮断（独立した「視聴室」には影響なし）。

---

## v1.29 (versionCode 30) - 2026-12-28
### 1. 日本語動画の英語音声トラック（吹き替え／自動吹き替え）対応の精度改善
- **モバイル版 YouTube (`m.youtube.com`) の複数音声・自動吹き替え検出強化 (`assets/youtube_en.js`)**:
  - プレーンテキスト／URLエンコード／Base64 の `xtags`（例：`acont=dubbed-auto:lang=en`）、`streamingData.formats`、およびモバイル版プレイヤーの入れ子短縮オブジェクト（`getAvailableAudioTracks()`）から英語吹き替え・英語自動吹き替えトラックを確実に検出し、日本語動画でも英語音声トラックがあれば許可して英語音声へ自動切替するように改善。
  - `queryPlayerApi` に `signatureTimestamp` 等を付与し、フィード巡回や再生直後の不完全な応答だけで英語吹き替え付きの日本語動画を誤って非表示・ブロックしないように修正（プレイヤーのトラック一覧確定まで待機）。
  - 設定メニュー親行（「音声トラック」等）を誤って隠さないよう調整しつつ、サブメニュー内の日本語音声・日本語字幕の選択禁止は引き続き維持。

### 2. YouTube Shorts アイコン・ナビゲーションタブの完全非表示
- **Shorts UI 要素の除去強化 (`assets/shorts.js`)**:
  - モバイル版下部バーの「Shorts / ショート」アイコン（`ytm-pivot-bar-item-renderer` / `.pivot-shorts`）、デスクトップ版サイドバー・ミニガイドのショートアイコン、チャンネルの「ショート」タブ、検索フィルタチップ、ショート棚・サムネイルバッジを CSS＋DOM 監視の両面で完全に非表示化。

---

## v1.28 (versionCode 29) - 2026-12-28
### 1. 広告・ポップアップ・別タブ広告ブロック強化（Pixiv 等対応）
- **通常リンクと広告リンクの厳密な区別 (`Policy.isAdLink` / `adblock.js`)**:
  - Pixiv 広告ドメイン（`ads-pixiv.net`, `imp.pixiv.net`, `d.pixiv.org`）および主要アフィリエイト・ポップアップ・クリック追跡ネットワーク（`a8.net`, `valuecommerce.com`, `accesstrade.net`, `linksynergy.com`, `ad.dmm.com`, `propellerclick.com`, `onclickalgo.com`, `ad-maven.com` 等）と広告専用サブドメイン接頭辞をブロック対象に追加。
  - Pixiv の外部遷移ラッパー `/jump.php` を展開して遷移先を判定し、広告・アフィリエイト・SNS への別タブ遷移はブロックしつつ、BOOTH 等の通常リンクや作品ページは正常に開けるように改善。
  - `adblock.js` に広告リンククリックの事前遮断、`window.open` の非ユーザー操作ポップアップ／ポップアンダー遮断、Pixiv ポップアップ広告要素の除去を追加（ログイン・決済・Cookie 同意画面・正規ダイアログは引き続き保護）。

### 2. バックグラウンドでの「新しいタブで開く」対応
- **現在の画面を維持して後ろで開く (`Main.openBackgroundTab`)**:
  - リンク長押しの「新しいタブで開く」および通常の `target="_blank"` リンクについて、現在の表示画面から切り替えずにバックグラウンドタブで開くように変更（タブ数バッジを即時更新・トースト通知）。
  - ログイン・決済ページは操作性を保つため現在のタブで開き、YouTube リンクは引き続き英語学習モード専用タブ（`YoutubeTab`）へ安全に振り分け。

### 3. YouTube の常時解放＋英語音声・英語字幕専用化
- **YouTube 24 時間利用可能（英語音声限定）**:
  - 既定ルール（`RemotePolicy` v2 / `policy.txt`）を YouTube 常時解放（0:00〜24:00）へ更新。1 日 30 分制限・朝 5 時リセット・30 分経過時の 2 倍×2 匹の猫表示・テザリング条件・ショート動画 24 時間ブロック・独立した視聴室および SNS ブロックはすべて維持。
- **英語音声のみ選択可・日本語字幕の選択禁止 (`assets/youtube_en.js`)**:
  - 日本語動画でも英語吹き替え音声があれば許可して英語音声を自動選択し、YouTube 設定メニュー内の非英語音声・非英語字幕オプションを非表示・選択不可に強化。
  - `player.setOption('captions', 'track', ...)` をフックして英語字幕（手動／自動生成／公式英語自動翻訳）と字幕 OFF のみを許可し、日本語字幕の選択を完全禁止。
  - 英語字幕が存在しない動画でも邪魔なバナーを出さず、英語音声のみでスムーズに再生可能（英語字幕の ON/OFF 切替・設定保存を維持）。

### 4. Antigravity / ChatGPT 共通開発環境と GitHub Actions 自動配信
- 完全なソースコードを非公開リポジトリ `mirai0099mattya-hash/nagi-browser` で一元管理し、GitHub Actions（`.github/workflows/ci-release.yml`）による自動テスト・オリジナル署名鍵による APK v3 署名・`android.txt` / `policy.txt` 生成・`nagi-browser-updates` への自動配信を整備。

---

## v1.27 (versionCode 28) - 2026-12-27
### ホーム画面バージョン表示と更新管理画面の追加
- **ホーム画面のバージョン表記**: タイトル「凪」の直上に、実際にインストールされているアプリの `PackageInfo` から動的取得したバージョン番号（例：`v1.27`）を薄いグレーの小さな文字で表示（固定文字列を廃止し、メニュー表記も動的取得に統一）。
- **更新管理画面 (`Updater.openUpdateManager`)**: ホーム画面のバージョン番号（またはメニューの「更新管理」）をタップすると、現在バージョン・自動更新状態・配信ルール状態を表示する更新管理画面を開き、以下の操作が可能。
  - 最新版の確認
  - 手動更新の実行
  - 自動更新設定（自動適用／確認のみ／オフ／配信ルール更新）
  - 更新履歴の確認（アプリ同梱の `assets/changelog.txt` をスクロール表示）
- **利用制限時間外での更新対応**: 閲覧制限中（登録Wi-Fi待ち等）や利用制限時間外でも更新管理画面および更新機能を利用可能に維持しつつ、一般サイトおよびSNS・動画サービスの閲覧制限は従来どおり厳密に維持。

---

## v1.26 (versionCode 27) - 2026-12-27
### 1. 外部リンク遮断の改善（遷移先ベース判定・ダウンロード対応）
- **遷移先基準のナビゲーション判定 (`Policy.navigationAction`)**: リンク元ではなくリダイレクト展開後の遷移先 URL・ドメインを基準に許可／遮断を判定。ChatGPT・Gemini・Google検索・大学関連サイト・PDF・Google Drive からの外部リンク・別タブ・リダイレクトを不要な遮断や毎回確認なしでスムーズに開けるように改善。
- **リダイレクト経由の SNS・広告回避防止**: Google (`/url`, `/imgres`), YouTube (`/redirect`), Facebook (`l.facebook.com`), 汎用リダイレクトパラメータを最大3ホップ展開し、遷移先が SNS・時間外 YouTube・広告ドメインの場合は即座に遮断。
- **認証・決済フローの保護**: Google / Microsoft / OpenAI / Apple / 大学 SSO (Shibboleth/IdP) / Amazon Payments / Stripe / PayPal / 3Dセキュア等の正規認証・決済画面および別タブ遷移を誤遮断しないように保護。
- **ファイルダウンロード対応 (`Main.startSafeDownload`)**: PDF・大学資料・Google Drive ファイル等を Cookie / User-Agent / Referer を引き継いで Android 標準 `DownloadManager` でダウンロード可能に改善（広告・SNS ドメインは遮断、`.apk` 等は確認ダイアログ付き）。

### 2. YouTube の完全英語化（英語学習モード・視聴室は不変）
- **英語音声限定ゲート (`assets/youtube_en.js`)**: YouTube 専用プロセス（`YoutubeTab`）のみに適用（独立した視聴室 `https://jp.mirai.nagi/`・30分制限・5時リセット・猫表示はすべて維持）。
  - 動画再生前に音声トラックメタデータを確認できるまで再生を待機・ロック（fail-closed）。
  - オリジナル英語音声および多言語動画の英語吹き替え音声のみ許可し、英語音声トラックを自動選択（タイトルや手動翻訳字幕のみでは英語音声と判定しない）。
  - 再生中に日本語音声など非英語音声へ切り替える操作（`setAudioTrack` API および設定メニュー操作）を無効化・差し戻し。
  - 検索結果・おすすめ・関連動画カードについてもバックグラウンドでプレイヤーメタデータを照会し、英語音声なしと確定した動画を一覧から除外（キャッシュ付き）。
- **英語字幕の完全制御**:
  - デフォルトで英語字幕 ON（優先順：手動英語字幕 → 自動生成英語字幕 → 公式英語自動翻訳字幕）。
  - プレイヤー上の「EN字幕: ON/OFF」ボタン・YouTube標準CCボタン・メニューから自由に切り替えでき、設定を永続保存（`SharedPreferences` + JSブリッジ `NagiYT`）。
  - 字幕 ON 時に英語字幕が利用できない場合は通知バナーを表示し、字幕 OFF なら英語音声のみで視聴可能。
  - 日本語字幕への自動切替を JS 監視とネイティブ層（`/api/timedtext` の `lang`/`tlang` フィルタ）の二重で禁止。

### 3. 広告ブロックの強化 (`assets/adblock.js` + `Policy.adHost`)
- 通信フィルタに日本のモバイル・ポップアップ・インタースティシャル広告ネットワークを追加。
- 強化 CSS + `MutationObserver` + 時間差スキャンにより、画面下部・横スライドイン広告、ポップアップ広告、画面中央・全画面オーバーレイ（`#google_vignette` 含む）、追従広告、強制別タブ広告、広告リダイレクト、除去後に残る空白コンテナや透明クリック妨害領域を自動除去（広告由来スクロールロックも解除）。
- ログイン画面・決済画面・Cookie 同意画面・正規ダイアログ・フォーム操作ボタンを保護する `isProtectedMeta` ガードを組み込み、誤爆を防止。

---

## v1.25 (versionCode 26) - 2026-12-25
### 閲覧ルール・時間制限の改定
- **一般サイト・Google検索の24時間開放**: テザリング条件（未登録または登録Wi-Fi接続中）を満たしている間、従来の `5:00〜17:00` 制限を撤廃し24時間閲覧・検索可能に変更。
- **SNS・娯楽動画サービスの原則24時間ブロック**: ニコニコ動画、Instagram / Threads、TikTok、Facebook / Messenger、X (旧Twitter)、Twitch、Bilibili、Abema、TVer、Netflix、Reddit 等をメイン遷移・サブリクエスト・ChatGPT引用・許可サイト編集・Drive同期すべてでブロック。Pixiv（広告除去付き）・Amazon.co.jp は引き続き利用可能。
- **YouTubeの時間帯制限（21:00〜翌1:00 JST）**: 直接のYouTube閲覧（`youtube.com` / `youtu.be` / `youtube-nocookie.com`）は `21:00〜00:59` のみ許可し、`01:00` 到達時に開いているYouTubeタブを自動クローズ。YouTubeショート遮断（24時間）、1日30分制限、朝5時リセット、テザリング限定、学習用例外（視聴室 `https://jp.mirai.nagi/` 内蔵プレイヤーでの24時間再生・ChatGPT引用・大学ドメイン・ロイロノート・Bridge Designer・Gemini）はすべて維持。

### 猫オーバーレイの強化
- 1日30分経過時に表示される猫のサイズを **従来の2倍** に拡大し、上下2レーン・逆位相で歩く **2匹** に増量（`CatTime.java`）。

### 自動アップデート・再インストール不要のルール配信
- **自動取得＆待機適用**: 固定配信先 `https://raw.githubusercontent.com/mirai0099mattya-hash/nagi-browser-updates/main/`（および既存互換フォールバック `https://nagi-browser-updates-mirai.scentedmidge1.chatgpt.site/`）の両方を巡回。起動時およびバックグラウンド（定期タイマー）で `android.txt` を確認し、新版があれば事前自動ダウンロードおよび署名・SHA-256・パッケージ名・versionCode検証を実施。
- **使用中の延期とワンタップ更新**: 閲覧中は更新を延期し、空のホーム画面（`:private` / `:youtube` 未稼働時）に `USER_ACTION_NOT_REQUIRED` で自動適用を試行。Android仕様により確認が必要な環境や「確認のみ」モードでは、ホーム画面の「更新を適用」ボタンまたは確認ダイアログから1タップで更新可能。
- **更新時のデータ・セッション維持**: 更新コミット直前にCookieフラッシュと開いているタブ状態を保存し、設定・ログイン情報・WebView閲覧状態・YouTube利用時間記録（`no_backup/daily`）を更新後も維持。
- **APK再インストール不要の署名付きルール配信 (`RemotePolicy`)**: 同一配信先の `policy.txt`（`NagiPolicy1` + アプリ署名鍵による `SHA256withRSA` 署名）により、YouTube許可時間帯・1日上限分数・リセット時刻・猫の数/倍率・追加許可/追加ブロックドメインをAPK再インストールなしで即時反映可能（未署名・改ざん・ダウングレードは拒否）。

### バックアップ・復元と上書き更新互換性
- **既存データの完全維持（上書き更新対応）**: 旧版 v1.24 と同一パッケージ名（`jp.mirai.nagi`）・同一署名鍵・同一配信先互換を維持し、上書き更新時は既存の許可サイト・ブックマーク・視聴室データ・ログイン状態・利用時間記録（`no_backup/daily`）をそのまま保持（上書き更新を自動判別し、不要な初回復元ダイアログを表示しない）。
- **整合性検証付きバックアップ・復元 (`NagiBackup` / `MigrationAssist`)**: メニューの「アカウントと同期・引き継ぎ」から `NagiBackup.txt`（SHA-256整合性検証付きフルバックアップ）の書き出し・復元、および `NagiSync.txt` からの復元に対応。書き出し時の自動リードバック検証・内部自動バックアップも搭載。

---

## v1.24 (versionCode 25) - 復元ベースライン（v1.21 からの差分機能を完全維持）
- **Amazon.co.jp 対応・通信改善**:
  - `www.amazon.co.jp` の既定許可サイト追加、`media-amazon.com` / `ssl-images-amazon.com` 等のアセット通信許可、`Sec-Fetch-Dest` に基づく `Policy.supportRequest` 静的アセット補完。
  - Amazon通信エラー・15秒空白検知時の再試行／公式アプリ（`com.amazon.mShop.android.shopping`）起動ダイアログ（`Main.shopOptions`、ホームタイル長押し対応）。
- **ChatGPT 引用リンク閲覧 (`citations`)**:
  - ChatGPTページ内リンクおよびChatGPTアプリからの外部遷移時に、制限中でも引用元ページ単体（SNS・YouTube・広告ドメイン除く）を新規タブで開ける `openCitation` / `pageOk` 機能。
- **既存コア機能 (v1.21 以前から継続)**:
  - EasyList / EasyPrivacy 91,221 ドメイン広告・トラッカー遮断 (`assets/domains.gz`)、CSS広告除去、YouTubeショート遮断＆動画広告倍速スキップ (`assets/shorts.js`)。
  - 端末内「視聴室」（タイマー・ルール相談・Android音声入力 `RoomVoice`）、ロイロノート互換UA・Microsoft認証、室工大Moodle公式アプリ認証連携、Googleパスワードマネージャー自動入力、Google Drive `NagiSync.txt` 3ウェイ同期、シークレットプロセス分離 (`:private`)、YouTubeプロセス分離 (`:youtube`)。
