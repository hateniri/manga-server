# 変更履歴

公開版の変更履歴です。版番号はセマンティックバージョニングに従い、git のタグ、Cargo.toml、配布イメージのタグを一致させます。

## 1.0.0 (2026-12-22)

- 初回公開。Docker イメージ (ghcr.io/hateniri/manga-server) で配布し、ソースコードは公開しない
- ライセンスを全製品共通の形へ統一 (独自の利用規約 TERMS.md で提供、全機能無料・業務利用可、提供者: 株式会社VAULT、著作権: 今井翔太)。LICENSE は規約への案内文に変更し、NOTICE を追加
- 公開主体を確定 (リポジトリ: github.com/hateniri/manga-server、イメージ: ghcr.io/hateniri/manga-server、製品ページ: tana.datavault.co.jp)
- 形式仕様を docs/manga-format.md (.manga 形式) と docs/http-api.md (CBZ の棚と HTTP API) に分離し、.cbz.kura.json の形式仕様を追記
- 初回公開に向けた一般化
  - 待ち受けポートの既定を 25701 に統一 (コード、Docker、compose 例、README で一致)
  - docker-compose.example.yml をビルド済みイメージ前提に変更し、YAML 構文エラーを修正
  - .env.example を追加し、パスワード設定の手順を README と導入マニュアルに明記
  - MCP と HTTP の版表示を Cargo.toml の版から取るよう統一
  - MANGA_PORT に不正な値を指定した場合は黙って既定値に戻らず、理由を表示して終了
  - MANGA_CBZ_ROOT / MANGA_INBOX に存在しないフォルダを指定した場合は起動時に警告
