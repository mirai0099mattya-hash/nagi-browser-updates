# 凪 Browser (jp.mirai.nagi) 更新履歴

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
