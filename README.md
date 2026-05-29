# Wi-Fi診断アプリ (Android)

ダイニーTS チーム向け Android ネイティブアプリ。飲食店の設置・現調作業で周辺 Wi-Fi 電波を計測し、チャンネル干渉を可視化する。

## 機能

| 機能 | 内容 |
|---|---|
| Wi-Fi スキャン | 周辺 AP の SSID・BSSID・RSSI・チャンネル・周波数帯を一覧表示 |
| 干渉判定 | 🟢 良好 / 🟡 注意（RSSI ≤ -65dBm）/ 🔴 危険（RSSI ≤ -75dBm）|
| バンドフィルタ | 2.4GHz / 5GHz を切り替えて確認 |
| チャンネルマップ | チャンネル別の AP 数をヒートマップで可視化 |
| 推奨チャンネル表示 | 干渉が最も少ないチャンネルを自動推奨 |
| Sheets 送信 | 既存 GAS エンドポイントに測定結果を送信（既存 Termux 版と同じ Sheets） |

## セットアップ

### 必要なもの
- [Android Studio](https://developer.android.com/studio) (最新版)
- Android 8.0 (API 26) 以上の端末またはエミュレータ

### 手順

1. **Android Studio でプロジェクトを開く**
   ```
   Android Studio → File → Open → この android/ ディレクトリを選択
   ```

2. **Gradle 同期を待つ**
   Android Studio が自動で依存関係をダウンロードする（初回は数分かかる）

3. **実機でビルド・実行**
   - USB で Android 端末を接続
   - 開発者オプション + USB デバッグを有効化
   - Android Studio の ▶ ボタンでインストール

4. **権限を許可**
   初回起動時に「位置情報の権限」を「常に許可」で承認する（Android 9+ の Wi-Fi スキャン要件）

## Sheets 送信の設定

アプリ右上の ☁ ボタンから送信ダイアログを開き、以下を入力：

| フィールド | 内容 |
|---|---|
| GAS URL | 既存 GAS デプロイの URL（`https://script.google.com/...` ） |
| 店舗 ID | 例: `S00123` |
| 店舗名 | 例: `和食やま` |
| 測定エリア | 例: `ホール中央` |
| メモ | 任意（例: `電子レンジ稼働中`） |

送信されたデータはスプレッドシートの `セッション` シートに `測定種別=詳細` で記録される。

## Android スキャン制限について

Android 9 以降、Wi-Fi スキャンは **4 回 / 2 分** にスロットリングされる。
上限に達すると「⚠️ スキャン制限中（既存結果を表示）」と表示されるが、直前のスキャン結果は引き続き確認できる。

開発・テスト時に制限を解除する場合：
```
設定 → 開発者オプション → Wi-Fi スキャンのスロットル → OFF
```

## ファイル構成

```
android/
├── app/
│   └── src/main/
│       ├── java/jp/dinii/wifimeasure/
│       │   ├── MainActivity.kt           # エントリポイント・ナビゲーション
│       │   ├── model/WifiNetwork.kt      # データモデル・干渉判定ロジック
│       │   ├── viewmodel/WifiScanViewModel.kt  # スキャン制御・状態管理
│       │   ├── network/SheetsUploader.kt # GAS への送信
│       │   └── ui/
│       │       ├── WifiScanScreen.kt     # スキャン結果一覧画面
│       │       └── ChannelMapScreen.kt  # チャンネルマップ画面
│       ├── AndroidManifest.xml
│       └── res/values/
│           ├── strings.xml
│           └── themes.xml
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```
