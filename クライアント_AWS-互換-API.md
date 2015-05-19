[[クライアント_HTTP]]の拡張版で、AWS 互換 API へアクセスするための認証処理が集約されています。
内部的には [ace-client](https://github.com/tily/ace-client) を利用しています。

* Barthes::Client::AceQuery2
* Barthes::Client::AceQuery3
* Barthes::Client::AceQuery4

## 環境変数

(TODO: 必須・オプションの区別)

| キー名                | 説明 |
|----------------------|-------|
| authorization_key    ||
| signature_method     ||
| authorization_prefix ||
| service              | サービス名 (AceQuery4 のみ) |
| region               | リージョン名 (AceQuery4 のみ) |
| host                 ||
| nonce                ||
| access_key_id_key    ||
| path                 ||
| use_ssl              ||
| endpoint             ||
| response_format      ||
| http_method          ||
| access_key_id        ||
| secret_access_key    ||
| timeout              ||
| headers              ||