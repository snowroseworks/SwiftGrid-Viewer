# SwiftGrid Viewer

**English**: [README\_en.md](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/README_en.md) | **Privacy Policy**: [日本語](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/PRIVACY_POLICY.md) / [English](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/PRIVACY_POLICY_en.md)

SwiftGrid Viewer は、画像・漫画・アーカイブ（ZIP / CBZ / RAR / CBR / 7z / CB7 / TAR）・動画をひとつの画面で軽快に閲覧・比較できる Windows 向け高速マルチペインビューアです。

完全ローカル（オフライン）で動作し、広告・トラッキング・外部へのデータ送信は一切ありません。

## 主な機能

- **マルチペイン表示（1〜4分割）**
  - 左右2枚・上下2枚・左1+右2・縦3列・横3段・2×2・縦4列・横4段に対応
  - 境界線をドラッグして比率を自在に調整
  - `連動(N枚送り)` / `連動(1枚ずらし)` / `独立マルチ` の3モード
- **漫画モード（見開き表示）**
  - 中央隙間なしの見開き結合表示、右→左綴じ切替
  - ワイド画像の自動単ページ表示、見開き組み合わせの `±1P` ずらし
- **アーカイブ・フォルダ対応**
  - ZIP / CBZ / RAR / CBR / 7z / CB7 / TAR を解凍せずに直接閲覧
  - 空の親フォルダを開いた場合もサブフォルダを自動再帰スキャン
- **動画再生**
  - Windows 標準プレーヤー（MediaElement）でそのまま再生可能
  - 任意の `libmpv-2.dll` を配置すると MKV / WebM、高速シーク、倍速再生、コマ送り、スクリーンショット保存に対応（※本体に `libmpv-2.dll` は同梱していません）
- **星評価・安全な整理機能**
  - 各枠上部に半透明の星ボタン（★1〜★5）を表示する星評価モード
  - 画像用・動画別フォルダへの確認付き一括移動（同名ファイルは自動リネーム）
- **表示・操作のカスタマイズ**
  - 左上情報オーバーレイの3段階切替（`表示` → `左上ホバー` → `非表示`）
  - 日本語 / English / OS言語自動判定の即時 UI 切替
  - スライドショー、サムネイル一覧、ブックマーク、回転・反転、拡大補間切替
  - 設定の自動バックアップおよび JSON 形式でのエクスポート／インポート

## 対応環境

- OS: Windows 10 (バージョン 2004 / Build 19041) 以降
- アーキテクチャ: x64

## 主なショートカット

| キー | 動作 |
| :--- | :--- |
| `←` / `→` / ホイール | 前へ / 次へ（動画時はシーク） |
| `Space` | スライドショー再生 / 停止 |
| `P` | 動画の再生 / 一時停止 |
| `1` 〜 `4` | 画面分割数の変更 |
| `L` | レイアウト切替 |
| `M` | 連動 / 独立モード切替 |
| `I` | 左上情報表示の切替（表示 → 左上ホバー → 非表示） |
| `F` / `F11` | 全画面表示 / 解除 |
| `G` | サムネイル一覧 |
| `Ctrl+D` | ブックマーク追加 / 解除 |
| `Ctrl+1` 〜 `5` / `Ctrl+0` | 星評価の付与 / 解除 |
| `O` / `Shift+O` | 見開き組み合わせのずらし（+1P / -1P） |

## 任意コンポーネント（`libmpv-2.dll`）について

より多くの動画形式や倍速再生・コマ送り・スクリーンショット保存を利用したい場合は、ご自身で入手した Windows x64 版 `libmpv-2.dll` を `%LOCALAPPDATA%\SwiftViewer\` に配置して再起動してください（アプリ内の「設定 → libmpv ガイド」からフォルダを開けます）。

## プライバシー・お問い合わせ

- プライバシーポリシー: [PRIVACY\_POLICY.md](https://github.com/snowroseworks/SwiftGrid-Viewer/blob/main/PRIVACY_POLICY.md)
- お問い合わせ: snowroseworks.support@gmail.com

© 2026 snowroseworks
