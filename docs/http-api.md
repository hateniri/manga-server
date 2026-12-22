# CBZ の棚と HTTP API

漫画棚サーバーの HTTP API、CBZ の棚、認証の仕様です。.manga 形式そのものの仕様は [manga-format.md](manga-format.md) にあります。

## CBZ の棚

- 環境変数 MANGA_CBZ_ROOT に CBZ の棚のルート (例: /data/doujin) を指すと、サーバーは起動時に棚を走査して {サークル}/{シリーズ}/*.cbz と .cbz.kura.json サイドカーからシリーズと冊のモデルを組み立てる。未設定なら CBZ の棚は無効
- シリーズ ID は棚の相対フォルダパスの sha256 先頭16桁。冊 ID も同じ規則で、棚ルートからの相対パスの sha256 先頭16桁とする。相対パスが変わらない限り再走査しても変わらないが、改名・移動すると変わる
- 商品 ID は productId 属性として保持するもので、冊の識別子ではない。一意とは限らず、セット商品では複数冊が同じ商品 ID を共有する
- 表紙は、CBZ と同名の .jpg サイドカー (例: 001 作品名.cbz に対して 001 作品名.jpg) があるときだけ表示される

### .cbz.kura.json の形式

CBZ ファイルと同名のサイドカー (例: 「001 作品名.cbz」に対して「001 作品名.cbz.kura.json」) に、その冊のメタデータを JSON で置く。任意の仕組みで、無くても棚には並ぶ (タイトルはファイル名、シリーズと作者はフォルダ名から決まる)。サーバーが読む項目は次のとおりで、未知の項目は無視される。

```json
{
  "schema": 3,
  "productID": "d_000000",
  "metadata": {
    "title": "作品名",
    "series": "シリーズ名",
    "number": "1",
    "author": "サークル名",
    "releaseDate": "2024-05-01",
    "genres": ["ジャンル1", "ジャンル2"]
  },
  "quality": { "pageCount": 24 }
}
```

- schema: このサイドカー形式の版番号 (現行は 3)
- productID: 商品 ID (文字列)。冊の識別子ではなく属性として保持される。無い場合は metadata.id を代替に使う
- metadata.title: 冊のタイトル。無い場合はファイル名から拡張子を除いたもの
- metadata.series: シリーズ名。無い場合は親フォルダ名
- metadata.number: 巻番号のラベル (文字列)。数値として解釈できる場合は巻順の並び替えに使う
- metadata.author: 作者・サークル名。metadata.circle でもよい。無い場合は {サークル}/{シリーズ} の2階層のサークル側フォルダ名
- metadata.releaseDate: 発売日 (YYYY-MM-DD)。先頭4文字を年としてシリーズ情報に使う
- metadata.genres: ジャンルの文字列配列。シリーズ単位で集約され、ジャンル別コレクションの生成に使う
- quality.pageCount: ページ数の申告。check-cbz が CBZ 内の画像エントリ数と突き合わせる。無い冊は目録を数えて決める

## キオスク API

CBZ の棚に対する読み取り専用 API。

- GET /api/kiosk/series — 作品の一覧 (id、title、subtitle=作者・年、author、year、books、cover)
- GET /api/kiosk/series/{id} — 作品の目次 (books は巻順。各冊は id、productId、title、number、pages、cover)
- GET /api/kiosk/covers/{seriesId}?w=幅 / GET /api/kiosk/books/{id}/cover?w=幅 — 指定サイズの表紙
- GET /api/kiosk/books/{id}/pages/{n} — ページ画像の逐次配信 (0 始まり)
- GET /api/kiosk/collections — コレクションの一覧
- GET /api/kiosk/collections/{id} — コレクションの所属シリーズ

コレクションは collections サブコマンドが棚から決定的に生成してキャッシュフォルダの collections.json に書く。種別は circle (フォルダ先頭のサークル名)、genre (kura.json のジャンル)、new (MANGA_ROOT の new_arrivals.json に載る商品IDのシリーズ)、all (全シリーズ)。生成するまではコレクションの API は 404 を返す。MCP には list_collections と get_collection がある。check-cbz サブコマンドは CBZ の棚の検証で、各冊の ZIP が開けることと画像エントリ数が kura.json の申告と一致することを突き合わせる。

## 受け箱

環境変数 MANGA_INBOX にフォルダを指すと、サーバーは約30秒ごとに受け箱を見て、入っている CBZ/ZIP と JPEG ページのフォルダを自動で .manga に変換して棚に並べ、index.json を作り直す。コピー途中のファイルを取り込まないよう、更新が10秒止まってから処理する。変換できた元は受け箱の .processed/ へ、失敗した元は .failed/ へ移す (元のファイルは消さない)。対応する画像は JPEG だけ。

## 認証と配信の境界 (HTTP)

- 認証は単一ゲート。MANGA_WEB_PASSWORD か MANGA_API_TOKEN のどちらかが設定されていれば、公開経路 (GET / の画面、POST /login、/api/health) 以外の全経路で、セッション Cookie か API トークンのどちらかを要求する。どちらも未設定なら無認証。キオスク中継は API トークンで接続する
- 401 の応答は {"error": "unauthorized", "login": true/false}。login はパスワードログインが使えるか (トークン専用構成では false で、ウェブ版はログイン画面ではなく案内を出す)
- ループバック以外で待ち受けるのに資格情報が無く、MANGA_ALLOW_OPEN=1 の明示指定も無い場合、サーバーは起動を中止する (サブコマンドには効かない)
- 認証が有効な構成では、画像・JSON の Cache-Control は public ではなく private になる。401 と /login の応答は no-store
- GET /index.json は、索引ファイルが無く棚に本が0冊なら空の索引 (bookCount 0、books 空、inboxEnabled を含む) を200で返す。本があるのに索引が無い場合と棚フォルダが読めない場合は503で理由を返す
- ウェブ版リーダーが読むのは .manga の棚だけ。CBZ の棚はキオスク API と MCP 用で、ウェブ版には表示されない

## 道具 (manga-server-rs のサブコマンド)

- pack: JPEG ページの集まり (フォルダまたは CBZ/ZIP) から .manga を作る。表紙サイドカー covers/{stem}.jpg も同時に作る。幅の正規化や再エンコードはしない
- index: 棚の .manga を走査して index.json を作り直す。追記は差分マージではなく全件再生成で行う
- check: .manga の棚の索引と実物の突き合わせ
- check-cbz: CBZ の棚の検証 (ZIP が開けるか、画像エントリ数が kura.json の申告と一致するか、冊 ID の重複が無いか)
- collections: コレクションを棚から生成し直す
- mcp: stdio の MCP サーバーとして起動する (読み取り専用、全10ツール)
