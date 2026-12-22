# セキュリティ

## 脆弱性の報告

脆弱性を見つけた場合は、公開の Issue には書かず、GitHub の Private vulnerability reporting (このリポジトリの Security タブ) から報告してください。

## 運用上の前提

- 通信は HTTP です。インターネットへ直接公開せず、VPN、Tailscale、HTTPS のリバースプロキシのいずれかを経由して使ってください
- MANGA_WEB_PASSWORD か MANGA_API_TOKEN のどちらかを必ず設定してください。ループバック以外で待ち受ける構成では、どちらも無いとサーバーは起動を中止します (MANGA_ALLOW_OPEN=1 で明示的に無認証を選ぶ場合を除く)
- パスワードのログイン試行には回数制限がありません。長いランダムな文字列を使ってください
