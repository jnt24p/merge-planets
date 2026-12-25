# Merge Planets スマホアプリ公開ガイド（iOS / Android）

このプロジェクトは **Capacitor + Google AdMob** で Android / iOS アプリ化できる状態まで構築済みです。

---

## 1. 今すぐできること（Android実機テスト）

Android Studio を入れなくても、GitHub Actions が自動でテスト用アプリ（`.apk`）をビルドします。

1. GitHubリポジトリの **Actions** タブを開く → `https://github.com/jnt24p/merge-planets/actions`
2. 最新の **Build Android APK** を開く
3. 一番下の **Artifacts** から `merge-planets-debug-apk` をダウンロード
4. Androidスマホで解凍して `app-debug.apk` を開いてインストール（※初回は「不明なアプリのインストールを許可」をオン）
   - 広告枠（コンティニュー / NEXT交換）は Google 公式のテスト広告が表示されるので、課金・BANの心配なく安全にテストできます。

---

## 2. ストア公開に必要なアカウントと費用

| サービス | 用途 | 費用 | 備考 |
|---|---|---|---|
| **Google AdMob** | リワード広告で収益化 | 無料 | アプリ登録して App ID と広告ユニットIDを発行 |
| **Google Play Console** | Android ストア公開 | **\$25**（初回のみ） | 本人確認・テスト（個人は12人×14日間のクローズドテスト）が必要 |
| **Apple Developer Program** | iOS ストア公開 | **年\$99** | ビルド・提出には Mac と Xcode が必要（クラウドMacサービスも利用可） |

> プライバシーポリシーURLはすでに用意済みで、審査フォームにそのまま使えます：
> `https://jnt24p.github.io/merge-planets/privacy.html`

---

## 3. 本番リリース前に差し替える3か所（AdMob ID）

AdMobアカウントを作成して Android / iOS それぞれの **アプリID** と **リワード広告ユニットID** を取得したら、以下の3ファイルを書き換えて `npx cap sync` を実行します。

1. **`www/index.html`**（`ADMOB_CFG`）
   - `testing: false` に変更
   - `iosRewardedId` / `androidRewardedId` を本番ユニットIDに変更
2. **`android/app/src/main/AndroidManifest.xml`**
   - `com.google.android.gms.ads.APPLICATION_ID` の値を本番 Android アプリIDに変更
3. **`ios/App/App/Info.plist`**
   - `GADApplicationIdentifier` の値を本番 iOS アプリIDに変更

---

## 4. ストア提出用ビルドの手順

### Android（Google Play）
1. PCに **Android Studio** をインストール
2. このリポジトリを `git clone` して以下を実行：
   ```bash
   npm install
   npx cap sync android
   npx cap open android
   ```
3. Android Studio のメニュー **Build → Generate Signed App Bundle / APK → Android App Bundle (.aab)** で署名付き `.aab` を書き出し、Google Play Console へアップロード。

### iOS（App Store）
1. Macに **Xcode** をインストール
2. このリポジトリを `git clone` して以下を実行：
   ```bash
   npm install
   npx cap sync ios
   npx cap open ios
   ```
3. Xcode の **Signing & Capabilities** で自分の Apple Developer Team を選択
4. メニュー **Product → Archive → Distribute App → App Store Connect** でアップロードし、TestFlight で実機確認のうえ審査提出。
