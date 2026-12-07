# nekoOS 2.0 — ソースツリーとビルド手順

nekoOS は LineageOS 23.0 (Android 16) をベースにしたカスタム ROM です。
このリポジトリは、LineageOS 23.0 ツリーに nekoOS のカスタマイズ層を
重ねるための local manifest (`nekoos.xml`) を提供します。

> 注：各リポジトリは公開前のレビュー期間中はプライベートです。

## 構成

| リポジトリ | 配置先 | 内容 |
|---|---|---|
| android_device_google_taimen | device/google/taimen | Pixel 2 XL デバイスツリー |
| android_device_google_wahoo | device/google/wahoo | wahoo 共通設定（AVB リロック設定を含む。鍵は含まない） |
| android_kernel_google_wahoo (branch: nekoos-2.0) | kernel/google/wahoo | KernelSU-Next 統合済みカーネル (GPL) |
| android_packages_apps_Updater | packages/apps/Updater | OTA アップデータ |
| android_packages_apps_DeskClock | packages/apps/DeskClock | 時計 |
| android_packages_apps_Glimpse | packages/apps/Glimpse | ギャラリー |
| android_packages_overlays_Lineage | packages/overlays/Lineage | Meow アイコン形状・フォント定義など |
| nekoos_frameworks_base_deltas | (copyfile で配置) | SettingsProvider シード、FontNekoBarlowOverlay、AppOpService 修正 |
| nekoos_vendor_deltas | (copyfile で配置) | ブランディング、既定壁紙、JP APN、vim 除外 |
| nekoos_vendor_neko-apps | vendor/neko-apps | 同梱アプリの配線と APK |
| nekoos_vendor_neko-gapps | vendor/neko-gapps | 最小 GMS の配線のみ（APK 実体は含まない） |

## ビルド手順 (taimen)

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-23.0
mkdir -p .repo/local_manifests
# このリポジトリの nekoos.xml を .repo/local_manifests/ に配置
repo sync
. build/envsetup.sh
breakfast taimen userdebug
mka bacon
```

署名は各自の鍵で行ってください（nekoOS の署名鍵は公開していません）。

## 注意

- **GMS ペイロード**: `vendor/neko-gapps` は配線のみで、Google アプリの
  APK 実体は含まれません。GMS 同梱版をビルドする場合は、各自で入手した
  GApps パッケージのファイルを `vendor/neko-gapps/files/` に配置してください。
  GMS なしでビルドする場合は `vendor/neko-gapps` プロジェクト自体を
  外してください（デバイスツリーの `lineage_taimen.mk` の include も外す）。
- **大容量 APK**: `vendor/neko-apps` の GoogleMessages.apk と
  NekoBrowser.apk は GitHub の制限のため Release アセットで配布します。
  ダウンロードして `vendor/neko-apps/files/` に配置してください。

## 他機種への移植（例：Pixel 7a / lynx）

- `device/google/taimen` と `device/google/wahoo` の2プロジェクトを、
  対象機種のデバイスツリーに差し替えてください。
- `kernel/google/wahoo` は対象機種のカーネルに差し替えてください
  （KernelSU の統合方法は nekoos-2.0 ブランチを参照）。
- アプリ・オーバーレイ・deltas・neko-apps / neko-gapps の各プロジェクトは
  そのまま利用できます。デバイス固有の設定（AVB、画面解像度依存の
  ブートアニメーション等）はデバイスツリー側で調整してください。

## ライセンス

各コンポーネントは上流（LineageOS / AOSP）のライセンスに従います。
カーネルは GPL です。Barlow フォントは SIL Open Font License 1.1 です。
