# Rune UI・Platform

Rune は実験採用（D02）。採用 Revision、対応 Rust Toolchain、必要な全 Patch は公式固定 Source から決定する。rune-kit の採否は未決定。公開 API を推測しない。

## UI 候補

Home、Resource 一覧、詳細、検索/Filter。Desktop と Mobile はデータ・操作契約を共有するが、Layout、Keyboard、Touch を各 Platform に適応させる。PDF/Markdown/HTML 等の本文表示、外部アプリ連携、配色・Navigation は未決定。情報階層、視認性、余白、アクセシビリティ、Motion の必要性を実際の画面で評価する。

## Platform・配布

| 対象 | 開発・検証方針 |
|---|---|
| Cloud Linux | Software Rendering を含む Headless 検証。製品配布対象とは別 |
| Windows | GitHub Actions で Build、Local で EXE 起動を検証 |
| Android | SDK/NDK/JDK 等を固定 Revision の手順で確認。APK Build と ADB 実機起動を Foundation で検証。ARM64 は実機 ABI 確認後に決定 |
| iOS | 当面保留 |

Android の Package ID・署名を維持して APK 更新とデータ保持を検証する。ADB を配布候補とし、Google Play 公開は前提にしない。署名鍵は公開 Git に入れない。

## 検証

固定 Revision の CLI に従い、--snap、--tree、--script 等が利用できることを確認し、画像を目視、必要な Motion は時間的変化も確認する。Headless 成功を Native Window・実機の成功扱いにしない。日本語 Font/IME、Touch、回転、Safe Area、戻る操作、URL/ファイル連携、GPU/Memory は実機で確認する。

必須機能、安定性、日本語、依存管理、対象 Platform の要件を満たせず改善が合理的でない場合は Tauri/Slint を再評価する。正式採用・閾値は検証後に決定。

参考：[Rune](https://github.com/anomalyco/rune)、[Android](https://github.com/anomalyco/rune/blob/dev/ANDROID.md)（開発 Branch の参照。実装時は固定 SHA）、[ADB](https://developer.android.com/tools/adb)、[Android signing](https://developer.android.com/studio/publish/app-signing)、[Tauri](https://tauri.app/)、[Slint](https://slint.dev/)。
