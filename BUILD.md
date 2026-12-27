# 凪 Browser ビルド・署名・配信手順書

## 1. ディレクトリ構成
- `AndroidManifest.xml` : アプリ定義（`package="jp.mirai.nagi"`, `versionCode="28"`, `versionName="1.27"`）
- `src/jp/mirai/nagi/*.java` : 全Javaソースコード（外部ライブラリ依存なし・純粋Android SDK構成）
- `res/drawable/icon.xml` : アプリアイコン（ベクター）
- `assets/` :
  - `domains.gz` : 広告・トラッカー遮断インデックス（91,221件）
  - `shorts.js` : YouTubeショート遮断・動画広告スキップスクリプト
  - `youtube_en.js` : YouTube英語音声限定・英語字幕制御スクリプト（`YoutubeTab`専用・視聴室非適用）
  - `adblock.js` : 動的DOM/CSS/オーバーレイ/スライダー/透明クリック妨害広告ブロック（ログイン・決済・同意画面保護付き）
  - `changelog.txt` : ビルド時に `CHANGELOG.md` から自動同梱される更新履歴（更新管理画面で表示）
  - `room/index.html`, `room/app.js` : 端末版「視聴室」
  - `license.txt` : CC BY-SA 3.0 ライセンス表記
- `build.sh` : APKビルド＆（鍵指定時のみ）v3正式署名スクリプト（PKCS12/JKS対応・エイリアス自動検出）
- `test.sh` / `tests/` : 自動検証テストスイート（Java＋Node.js＋E2E署名/検証パイプライン）
- `scripts/ReleaseSigner.java` : `android.txt` / `policy.txt` 署名生成ツール（証明書SHA-256一致ガード付き）
- `scripts/VerifyReleaseBundle.java` : 署名済みAPK・`android.txt`・`policy.txt` をアプリ本体と同一の検証ロジックで一括検証するCLI
- `scripts/VerifyBackup.java` : `NagiSync.txt` / `NagiBackup.txt` の整合性検証CLI
- `scripts/package_release.sh` : リリース成果物一式（APK・`android.txt`・`policy.txt`・ソースZIP・履歴・手順書）のパッケージング＆秘密鍵混入検査スクリプト

## 2. 必要環境
- JDK 11 以上（現在 OpenJDK 21 で動作確認済み）
- Node.js 18 以上（現在 Node.js 22 で JS 資産テスト実行済み）
- Android SDK:
  - `platforms/android-34` (`android.jar`)
  - `build-tools/35.0.0` (`aapt2`, `d8`, `zipalign`, `apksigner`)
- 環境変数 `ANDROID_HOME`（未設定時は `/opt/android-sdk` を使用）

## 3. 未署名ビルドと自動テスト
元の署名鍵がなくてもビルドと全自動テストを実行できます：

```bash
./test.sh
```
生成物：`build/Nagi-1.27-unsigned.apk`

## 4. 既存アプリとの更新互換性を維持した正式署名と配信ファイル生成
> **重要（署名鍵の保護）**
> - 既存端末へ上書き更新・自動更新するには、必ず現行 v1.21〜v1.26 と同一の署名鍵を使用してください。
>   - 期待される証明書 DN: `CN=Nagi` (RSA 3072-bit)
>   - 期待される証明書 SHA-256: `20c8b921edf5a6abc5faf4f7522ffb0faf6c10dd6022e28003ad6643eeecb9d8`
> - Keystoreファイル（`.p12` / `.jks`）やパスワードはリポジトリや `src.zip` の中に置かず、プロジェクト外の安全なパスに保管し、環境変数経由で渡してください。
> - `ReleaseSigner` および `VerifyReleaseBundle` は証明書SHA-256が上記と一致しない場合、誤署名を防止するためエラーで停止します。

正式署名付きAPK (`android-28.apk` / `Nagi-1.27.apk`)、`android.txt`、`policy.txt` の一括生成・検証：

```bash
export NAGI_KEYSTORE="/secure/path/to/Nagi-signing-private.p12"
export NAGI_KS_PASS="..."

./scripts/package_release.sh
```

これにより `/home/antigravity/nagi-releases/v1.27/`（および `/home/antigravity/dist/`）に以下が出力されます：
- `android-28.apk` / `Nagi-1.27.apk`（APK Signature Scheme v3 署名済み・上書き更新対応）
- `android.txt`（`android 28 <SHA256_BASE64> <RSA_SIGNATURE_BASE64>`）
- `policy.txt`（署名付き既定ルール配信ファイル）
- `Nagi-1.27-src.zip`（秘密鍵・パスワードを含まない完全なソースコード一式・自動混入検査済み）
- `CHANGELOG.md` / `BUILD.md`

固定配信先：
- プライマリ（GitHub 自動配信先）：`https://raw.githubusercontent.com/mirai0099mattya-hash/nagi-browser-updates/main/`
- フォールバック（既存 ChatGPT サイト互換）：`https://nagi-browser-updates-mirai.scentedmidge1.chatgpt.site/`

`android-28.apk`・`android.txt`・`policy.txt` を配信先に配置すると、アプリが自動で検知・署名検証・上書き更新します（既定で両配信先を自動巡回し、署名検証に通った最新バージョンを採用します）。別の配信先を使う場合のみ `NAGI_UPDATE_URL` / `NAGI_FALLBACK_UPDATE_URL` で上書き可能です。

## 5. APK再インストールなしでのルール変更配信 (`policy.txt`)
v1.25 以降の端末では、同じ配信先に署名付き `policy.txt` を置くことで、APKを再ビルド・再インストールせずに設定を更新できます。

`policy.unsigned.txt` の例：
```ini
NagiPolicy1
version=1
general_24h=true
youtube_start=21
youtube_end=1
youtube_limit_min=30
reset_hour=5
cat_count=2
cat_scale=2
add_allow=
add_block=
remove_block=
```

署名コマンド：
```bash
java -cp build/test-classes ReleaseSigner policy policy.unsigned.txt policy.txt
```
生成された `policy.txt`（末尾に `#SIG <Base64>` 付き）を配信先に配置すると、アプリの起動時・定期確認時・メニューの「自動更新 → 配信ルールを更新」実行時に署名検証のうえ即時反映されます。
