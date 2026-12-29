# 凪 Browser ビルド・署名・配信手順書

## 1. ディレクトリ構成
- `AndroidManifest.xml` : アプリ定義（`package="jp.mirai.nagi"`, `versionCode="29"`, `versionName="1.28"`）
- `src/jp/mirai/nagi/*.java` : 全Javaソースコード（外部ライブラリ依存なし・純粋Android SDK構成）
- `res/drawable/icon.xml` : アプリアイコン（ベクター）
- `assets/` :
  - `domains.gz` : 広告・トラッカー遮断インデックス（91,221件）
  - `shorts.js` : YouTubeショート遮断・動画広告スキップスクリプト
  - `youtube_en.js` : YouTube英語音声限定・英語字幕専用制御スクリプト（`YoutubeTab`専用・視聴室非適用）
  - `adblock.js` : 動的DOM/CSS/オーバーレイ/Pixivポップアップ・別タブ広告リンク遮断（ログイン・決済・同意画面保護付き）
  - `changelog.txt` : ビルド時に `CHANGELOG.md` から自動同梱される更新履歴（更新管理画面で表示）
  - `room/index.html`, `room/app.js` : 端末版「視聴室」
  - `license.txt` : CC BY-SA 3.0 ライセンス表記
- `.github/workflows/ci-release.yml` : GitHub Actions 自動テスト＆正式署名・配信ワークフロー
- `build.sh` : APKビルド＆（鍵指定時のみ）v3正式署名スクリプト（`AndroidManifest.xml` からバージョン自動取得）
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
- 環境変数 `ANDROID_HOME`（未設定時は `/opt/android-sdk` または `/usr/local/lib/android/sdk` を自動検出）

## 3. 未署名ビルドと自動テスト
元の署名鍵がなくてもビルドと全自動テストを実行できます：

```bash
./test.sh
```
生成物：`build/Nagi-1.28-unsigned.apk`

## 4. GitHub Actions による正式署名と自動配信（推奨・Antigravity / ChatGPT 共通）
通常は非公開リポジトリ `mirai0099mattya-hash/nagi-browser` の GitHub Actions を使用します：
1. `AndroidManifest.xml`（`versionCode` / `versionName`）と `CHANGELOG.md` を更新して `main` へ push。
2. リリースタグ（例：`git tag v1.28 && git push origin v1.28`）を push、または Actions 画面から `workflow_dispatch`（`publish=true`）を実行。
3. `verify` ジョブ成功後、`release` ジョブが Secrets のオリジナル署名鍵で署名・検証し、`mirai0099mattya-hash/nagi-browser-updates` へ自動配信します。

## 5. ローカルでの正式署名と配信ファイル生成
> **重要（署名鍵の保護）**
> - 既存端末へ上書き更新・自動更新するには、必ず現行 v1.21〜v1.27 と同一の署名鍵を使用してください。
>   - 期待される証明書 DN: `CN=Nagi` (RSA 3072-bit)
>   - 期待される証明書 SHA-256: `20c8b921edf5a6abc5faf4f7522ffb0faf6c10dd6022e28003ad6643eeecb9d8`
> - Keystoreファイル（`.p12` / `.jks`）やパスワードはリポジトリや `src.zip` の中に置かず、プロジェクト外の安全なパスに保管し、環境変数経由で渡してください。
> - `ReleaseSigner` および `VerifyReleaseBundle` は証明書SHA-256が上記と一致しない場合、誤署名を防止するためエラーで停止します。

正式署名付きAPK (`android-29.apk` / `Nagi-1.28.apk`)、`android.txt`、`policy.txt` の一括生成・検証：

```bash
export NAGI_KEYSTORE="/secure/path/to/Nagi-signing-private.p12"
export NAGI_KS_PASS="..."

./scripts/package_release.sh
```

固定配信先：
- プライマリ（GitHub 自動配信先）：`https://raw.githubusercontent.com/mirai0099mattya-hash/nagi-browser-updates/main/`
- フォールバック（既存 ChatGPT サイト互換）：`https://nagi-browser-updates-mirai.scentedmidge1.chatgpt.site/`

## 6. APK再インストールなしでのルール変更配信 (`policy.txt`)
v1.25 以降の端末では、同じ配信先に署名付き `policy.txt` を置くことで、APKを再ビルド・再インストールせずに設定を更新できます。

`scripts/default-policy.txt`（v1.28 既定）：
```ini
NagiPolicy1
version=2
general_24h=true
youtube_start=0
youtube_end=24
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
java -cp build/test-classes ReleaseSigner policy scripts/default-policy.txt policy.txt
```
生成された `policy.txt`（末尾に `#SIG <Base64>` 付き）を配信先に配置すると、アプリの起動時・定期確認時・メニューの「自動更新 → 配信ルールを更新」実行時に署名検証のうえ即時反映されます。

### 試験的な制限の配信・解除

- 現行 v3 は `youtube_start=0` / `youtube_end=0` により通常 YouTube を終日停止し、`add_block` で追加 SNS を停止。視聴室の埋め込み再生例外は維持する。既存のAPKリリース番号は変更しない。
- ルールのみの正式配信は、検証済み main から既存 CI の `publish=true` と `policy_only=true` を明示して実行する。署名・検証後に公開リポジトリの `policy.txt` だけを更新する。Androidのインストール確認は不要。
- 解除時は **policy version を必ず増やし**、YouTube時間を元の `0`～`24` に戻し、追加ブロックの設定と関連テストを元に戻して同じ手順で配信する。古い署名済みポリシーを再配置しても既存端末には反映されない。
