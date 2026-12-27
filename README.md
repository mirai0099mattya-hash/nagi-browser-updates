# 凪 Browser (jp.mirai.nagi) 公式自動アップデート配信リポジトリ

このリポジトリは Android 制限ブラウザ「凪 Browser (`jp.mirai.nagi`)」の署名済み自動アップデートおよび署名付きルール配信（`policy.txt`）の固定配信先です。

## 最新版 (v1.26 / versionCode 27)
- `android.txt` : 最新リリースの署名済み更新マニフェスト（`SHA256withRSA` + APK `SHA-256`）
- `android-27.apk` / `Nagi-1.26.apk` : v1.26 (`versionCode 27`) 元の署名鍵で APK Signature Scheme v3 署名済み（旧版 v1.24 / v1.25 からアンインストール不要で上書き更新・自動更新可能）
- `policy.txt` : APK 再インストールなしで適用される署名済みルール設定（`NagiPolicy1`）
- `Nagi-1.26-src.zip` : v1.26 完全ソースコードアーカイブ（秘密鍵・パスワードを含まないことを自動監査済み）
- `CHANGELOG.md` : 更新履歴
- `BUILD.md` : ビルド・署名・配信手順書

## セキュリティ方針
- 署名鍵（`.p12` / `.jks`）およびパスワードは本リポジトリには一切含まれません。
- アプリ本体はインストール済み APK 自身の証明書（`CN=Nagi` / SHA-256 `20c8b921edf5a6abc5faf4f7522ffb0faf6c10dd6022e28003ad6643eeecb9d8`）で `android.txt`・APK・`policy.txt` をすべて検証します。
