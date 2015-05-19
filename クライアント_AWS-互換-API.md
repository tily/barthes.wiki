[[クライアント_HTTP]]の拡張版で、AWS 互換 API へアクセスするための認証処理が集約されています。
内部的には [ace-client](https://github.com/tily/ace-client) を利用しています。

| クラス名 | 説明 |
|---------|------|
| Barthes::Client::AceQuery2 | Signature 2 用クライアント |
| Barthes::Client::AceQuery3 | Signature 3 用クライアント |
| Barthes::Client::AceQuery4 | Signature 4 用クライアント |


## 環境変数

(TODO: 必須・オプションの区別)

| キー名                | 説明 |
|----------------------|------|
| endpoint             |エンドポイント (必須、http(s):// を含まないもの) |
| access_key_id        |アクセスキーID (必須) |
| secret_access_key    |シークレットアクセスキー (必須) |
| path                 |リクエストパス (オプション、デフォルト=/、全クラス共通) |
| signature_method     |署名方式 (オプション、デフォルト=HmacSHA256、AceQuery2,AceQuery3 のみ) |
| authorization_key    |認証情報を送る HTTP ヘッダ名 (オプション、デフォルト=authorizaiton、AceQuery3 のみ) |
| authorization_prefix |認証情報を送る HTTP ヘッダの値に指定する接頭辞 (オプション、デフォルト=AWS3-HTTPS、AceQuery3 のみ) |
| service              | サービス名 (AceQuery4 のみ) |
| region               | リージョン名 (AceQuery4 のみ) |
| host                 ||
| nonce                ||
| access_key_id_key    ||
| use_ssl              ||
| response_format      ||
| http_method          ||
| timeout              ||
| headers              ||