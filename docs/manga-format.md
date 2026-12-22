# .manga 形式仕様 v1

漫画を読むための単一ファイル形式「.manga」の仕様です。同人漫画、一般漫画、縦長漫画をこの1形式で扱います。

推定で済ませがちなもの (表紙はどのページか、タイトルの読みと並び順) を、すべてデータとして持つのがこの形式の目的です。サーバー (manga-server) と検証コマンドはこの仕様を前提に読み、検査します。仕様と実装が食い違う場合は、どちらが正かを確認して直します。

CBZ の棚と HTTP API の仕様は [http-api.md](http-api.md) にあります。

## コンテナ (強制規則)

- ZIP コンテナ、拡張子は .manga
- ルートに manifest.json (UTF-8) を置く。エントリ名は UTF-8
- エントリ名の重複は禁止 (重複があるファイルは形式エラーとして読まない)
- ZIP64 は使わない。暗号化エントリは使わない
- 終端レコード (EOCD) は完全な形でファイル末尾に置く。切断されたファイルは読まない
- ページ画像のエントリは無圧縮 (stored、method 0) で格納する。画像自体が圧縮済みのため二重圧縮を避け、サーバーが任意ページだけを部分取得できるようにするため。manifest.json は stored でも deflate でもよい (展開後の上限は 64MiB)
- manifest.json は先頭に置くことを推奨する (必須ではない)。リーダーは manifest だけ先に読めば、画像なしで棚表示と冊情報を描ける

## manifest.json

必須項目:

- format: "manga"
- version: 1
- id: 作品の安定 ID (UUID)。ファイル名や置き場所が変わっても同一性はこれで追う
- titles: { original, display, reading }。original は出所としての原題で不変。display は表示名。reading は読み仮名で、並び替えはこれで行う。無い項目は null
- type: "paged" (通常のページ物) または "strip" (縦長)
- pages: ページ宣言の配列 (下記)。pageCount は pages の長さと一致させる

任意項目 (実運用で使っているもの):

- source: { store, productId, url, ... } 出所。取得できない等の状態もここに記録する
- acquisition: { acquiredDate, acquiredContext } 入手の記録。発売日とは別に持つ
- series: { name, nameReading, volume: { number, fraction, label, kind, raw } }
- creators: [{ role, name, reading }]。role は circle、著者、作画など
- readingDirection: "rtl" (既定) または "ltr"
- releaseDate: YYYY-MM-DD
- genres、tags: 文字列の配列
- synopsis: { original, display } の2層
- language、ageRating
- coverDecision: 表紙を人手で選んだ場合の判断の記録
- provenance: { convertedFrom, converter, kuraSchema, ... } 変換の来歴

## ページ宣言

pages 配列で全ページを順に宣言する。各ページ:

- file: コンテナ内のパス (例: pages/0001.jpg)。必須
- width、height: 実寸
- hash: "sha256:..." 形式の内容ハッシュ。同一性の確認と改竄検知のため (進捗同期のためではない)
- codec: "jpeg" など、使用コーデックをページごとに宣言する。標準は JPEG、AVIF と WebP も許容する
- role: cover (表紙)、backCover (裏表紙)、illustration (口絵)、content (本文)、colophon (奥付)、extra (あとがき・特典)

表紙は「タイトルが入っているページ」という推定ではなく、role=cover の宣言で決まる。

## 表紙 (棚側の慣例)

- 棚に置くときは、表紙画像を covers/{stem}.jpg としてパッケージの外にも置く (stem はファイル名から拡張子を除いたもの)。アプリの一覧表示はこのサイドカーを使う
- パッケージ内の表紙は role=cover のページが正で、サイドカーはその複製であること。再変換したら両方を更新する

## 索引 (index.json) との関係

- 索引は棚側のファイルで、パッケージの外にある。各冊について file (棚相対パス)、fileSizeBytes、pageCount、cover (サイドカーの相対パス) を持ち、check が実物と突き合わせる
- 索引の冊とパッケージの対応は file で決まる。同じ実ファイルを複数の索引エントリが指すことは無い (check が検出する)

## 検証 (check が見るもの)

- 索引の全冊について、実ファイルの有無とサイズ、表紙の有無、manifest の pages 配列の存在とページ数を照合する
- 形式エラー (重複エントリ、切断、manifest が開けない) は、その冊の問題として報告し、全体は止めない

## 予約 (設計済み、v1 では未実装)

- 見開きの宣言 (spreads、ページの spread 情報と firstSide、cover の fit=whole)
- strip の話数区切り (episodes)
- これらは変換も読み取りもまだ対応していない。実装する時点でこの仕様を改訂して必須・任意を定める

## 版の扱い

- version は manifest の項目で持つ。互換を壊す変更は version を上げ、この文書も版を上げる
- 進捗 (読みかけ位置) は形式に持たせない。端末ローカルにだけ持つ
- アーカイブ状態は作品の属性ではないので形式に入れない。ライブラリ側の管理データとして持つ
