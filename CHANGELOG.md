# 更新履歴

更新履歴はこのファイルに記録します。

## v2.0.1（2026-12-09）

### 変更

- コード整形とディレクトリ構造の見直し。整形設定（`.editorconfig` / `.prettierrc.json`、インデント2・LF・末尾改行あり）を新規追加し、Web コード全体（HTML / CSS / JS / JSON）を Prettier 3 で一貫整形した。整形による文字列・ロジック・表示テキストの変化がないことを旧版との比較と全テストで確認した。
- ディレクトリ構造は sabasute と同じルート配置型（index.html / style.css / app.js / sw.js / manifest.webmanifest / icons / tests）に既に揃っているため、公開 URL と資産パスは変更しなかった。参照のない追跡対象ファイルは無かったため除去も行っていない。
- Service Worker のキャッシュ名を sekiya-v3 に変更した。

## v2.0.0（2026-12-09）

### 変更

- HTML / CSS / JS の基礎を再設計（sabasute v3.1.0 方式）。HTML はセマンティック構造（header / nav / main / section / footer、見出し階層、skip link）へ書き直し、見出しの絵文字を廃止。フッターはブランド＋説明＋ナビ構成に統一した。
- CSS は style.css をデザイントークン→ベース→レイアウト→コンポーネント→座席表→印刷の層構成で書き直し。配色・雰囲気は維持し、本文・補助文字のコントラスト比 4.5:1 以上を確認した。テーマ切り替えは絵文字から SVG アイコンに変更した。
- JS は機能ロジックと期待値を変えず、DOM 配線部分のコメントとテーマ切り替えの土台を整理した。純粋ロジック（js/seat-core.js）は変更していない。
- Service Worker のキャッシュ名を sekiya-v1 から sekiya-v2 に変更した。

## v1.0.0（2026-11-28）

### 追加

- 単体テストを新規作成（`tests/`、Node 標準のテストランナー、27件）。名前パース、グリッド検証、シャッフルの不変条件、自動拡張の計算、結果テキスト、保存データの検証を固定。
- CI に手動実行（workflow_dispatch）と単体テストのステップを追加。

### 変更

- 全体を作り直し（再作成）：旧実装と同一仕様のまま、純粋ロジックを `js/seat-core.js` に分離。保存形式（localStorage キー `sekiya-data` / `sekiya-theme`）と結果テキストの形式は従来どおりで、既存利用者のデータはそのまま引き継がれる。
- バージョン表記を日付管理から 1.0.0 にリセット。Service Worker のキャッシュ名を sekiya-v4 から sekiya-v1 に変更。
- Windows 版 exe を GitHub Release に添付しない運用に変更（Release はノートのみ）。Windows 版は `windows/build.bat` / `windows/build.sh` でビルドする。
