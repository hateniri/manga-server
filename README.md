# 漫画棚サーバー

自分の NAS に置いて、同人誌コレクションを自分で配信・整理するためのサーバーです。単一バイナリで動き、データベースは要りません。ブラウザのウェブ版リーダーと、AI (MCP) から使えます。

2つの棚を持てます。

- .manga の棚: 専用形式 .manga の本を並べる棚。ウェブ版リーダーで読めるのはこちらです
- CBZ の棚: ふつうの CBZ ファイルを {サークル}/{シリーズ}/ のフォルダ構成で並べる棚。一覧・表紙・ページ配信とコレクション (サークル別・ジャンル別・新着) の生成に使います。ウェブ版リーダーには表示されません

初めての方は、画面操作だけで追える [導入マニュアル](docs/導入マニュアル.md) を先に読んでください。この README は全体像と設定の参照用です。

## 導入 (Docker、推奨)

NAS の Docker で使うのが普通の形です。

```sh
cp docker-compose.example.yml docker-compose.yml
cp .env.example .env
# .env の MANGA_WEB_PASSWORD にパスワードを設定する
# docker-compose.yml の volumes を、自分の本の置き場所に合わせて書き換える
docker compose up -d
```

ブラウザで http://<NASのアドレス>:25701/ を開き、設定したパスワードでログインすると、ウェブ版リーダーでそのまま棚を読めます。/api/health が {"status": "ok", ...} を返せば動いています。初回は棚が空でもエラーにはならず、本の入れ方が画面に表示されます。

パスワード (MANGA_WEB_PASSWORD) か API トークンのどちらも無いまま、LAN 側へ公開する設定では起動を中止します。これは、認証なしで外部から読める状態を誤って作らないためです。自分のパソコンの中だけで使う場合 (127.0.0.1 で待ち受け) は認証なしでも起動します。

## 安全上の注意

- 通信は HTTP です。ルーターでポートを開放してインターネットへ直接公開しないでください。外出先から使う場合は、VPN、Tailscale、HTTPS のリバースプロキシのいずれかを経由してください
- パスワードはログイン試行の回数制限がありません。長いランダムな文字列を使ってください

## 設定 (環境変数)

基本の設定は compose の environment か .env で行います。

| 変数 | 既定値 | 意味 |
|---|---|---|
| MANGA_WEB_PASSWORD | (なし) | ウェブ版リーダーのパスワード。設定するとログインが必要になり、ログイン後は30日間 Cookie で入れる。データ経路は Cookie か API トークンのどちらかで守られる (/api/health を除く) |
| MANGA_API_TOKEN | (なし) | 設定すると全データ経路にトークン認証が付く (アプリ・外部連携用。/api/health は除く) |
| MANGA_PORT | 25701 | 待ち受けポート。不正な値を指定すると理由を表示して終了する |
| MANGA_ROOT | manga | .manga の棚のルート。index.json と本と表紙を置く。Docker では /data/manga に設定済み |
| MANGA_CBZ_ROOT | (なし) | CBZ の棚のルート。指定したフォルダが存在するときだけ有効。存在しないフォルダを指定すると起動時に警告する |
| MANGA_INBOX | (なし) | 受け箱フォルダ。指定したフォルダが存在するときだけ有効。存在しないフォルダを指定すると起動時に警告する。Docker では /data/inbox に設定済み |
| MANGA_CACHE_DIR | 実行ファイルの隣の cache | 表紙の縮小画像や索引キャッシュの置き場所。Docker では /data/cache に設定済み |

上級者向けの設定です。通常は変更不要です。

| 変数 | 既定値 | 意味 |
|---|---|---|
| MANGA_BIND | 127.0.0.1 | 待ち受けるアドレス。Docker ではイメージ側で 0.0.0.0 に設定済み |
| MANGA_ALLOW_OPEN | (なし) | 1 を指定すると、ループバック以外で待ち受ける場合でも認証なしで起動する |
| MANGA_BOOK_CACHE | 48 | メモリに保持する本の数 |

## 本の入れ方

- 受け箱: MANGA_INBOX に CBZ/ZIP や JPEG ページのフォルダを入れると、約30秒ごとに自動で .manga に変換して棚に並びます。変換できたものは受け箱の .processed/ へ、失敗したものは .failed/ へ移ります (元のファイルは消えません)。対応する画像は JPEG だけです。既存の蔵書フォルダを受け箱に指定しないでください (処理済みの元ファイルが移動します)
- CBZ の棚: {サークル}/{シリーズ}/ の下に .cbz を置くだけです。サーバーを再起動すると走査して取り込みます。表紙は、CBZ と同名の .jpg (サイドカー) があるときだけ表示されます。メタデータは .cbz.kura.json サイドカー (任意、形式は [CBZ の棚と HTTP API](docs/http-api.md)) から読みます
- .manga の棚: JPEG ページの集まり (フォルダまたは CBZ/ZIP) から、付属の変換機能で手動でも作れます。.manga を直接置いた場合は index の実行が必要です

```sh
manga-server-rs pack <ページのフォルダ|CBZ> --out-dir <MANGA_ROOT> --title <タイトル>
manga-server-rs index   # 棚から index.json を作り直す
```

Docker では次のように実行します。

```sh
docker compose exec manga-server manga-server-rs index
```

受け箱で作った本には、サークル、シリーズ、発売日が入りません。巻ごとに別の作品として並びます。

## 検証とコレクション

```sh
manga-server-rs check       # .manga の棚と index.json の突き合わせ
manga-server-rs check-cbz   # CBZ の棚の検証 (開けるか、ページ数が合うか)
manga-server-rs collections # コレクションを棚から生成し直す
```

コレクションは collections の実行で生成します。実行するまではコレクションの API は 404 を返します。「新着」コレクションは、MANGA_ROOT の new_arrivals.json に {"productIds": ["..."]} と書いた商品のシリーズで作られます。

## MCP (AI から棚を使う)

```sh
manga-server-rs mcp
```

stdio の MCP サーバーとして動き、棚の検索・一覧・詳細・コレクション取得ができます (読み取り専用、全10ツール)。Claude や Codex などの MCP クライアントに、このコマンドをサーバーとして登録して使います。Docker では `docker exec -i manga-server manga-server-rs mcp` です。

## できないこと

- ウェブ版リーダーで CBZ の棚を読むこと (CBZ は受け箱で .manga に変換してください)
- PNG や WebP を含む本の変換 (対応は JPEG のみ)
- 読みかけ位置の端末間同期 (ブラウザごとに保存されます)
- メタデータの編集画面 (サイドカーや変換時の指定で入れます)

## 形式仕様

.manga 形式の仕様は [docs/manga-format.md](docs/manga-format.md)、CBZ の棚と HTTP API の仕様は [docs/http-api.md](docs/http-api.md) にあります。形式を公開しているので、将来このサーバーを使わなくなっても蔵書を取り出せます。

本ソフトウェアはソースコードを公開せず、Docker イメージで配布します。配布イメージは ghcr.io/hateniri/manga-server 、このリポジトリは https://github.com/hateniri/manga-server です。不具合の報告や要望は、このリポジトリの Issues へお願いします。製品ページは https://tana.datavault.co.jp/manga/ にあります。

## ライセンス

漫画棚サーバー利用規約（同梱の TERMS.md）で提供します。全機能無料で、業務にもご利用いただけます。
提供: 株式会社VAULT ／ 著作権: 今井翔太
第三者コンポーネントには、それぞれのライセンスが適用されます（NOTICE および THIRD-PARTY-LICENSES を参照）。
