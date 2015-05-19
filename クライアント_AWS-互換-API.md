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
| host                 | ホスト名 (オプション、デフォルト=endpointに指定したもの、AceQuery2,AceQuery4 のみ) |
| nonce                | nonce 文字列 (オプション、デフォルト=指定しない、AceQuery3 のみ) |
| access_key_id_key    |アクセスキーIDを指定する際の文字列 (オプション、デフォルト=AWSAccessKeyId、AceQuery2,AceQuery3 のみ) |
| use_ssl              |SSL を利用するか (オプション、デフォルト=true、全クラス共通) |
| response_format      |フォーマット (オプション、デフォルト値=xml、全クラス共通、json も指定可能) |
| http_method          |HTTP メソッド (オプション、デフォルト値=post、全クラス共通) |
| timeout              |タイムアウト値 (オプション、デフォルト=指定しない、全クラス共通) |
| headers              |追加リクエストヘッダ (オプション、デフォルト={}、AceQuery2,AceQuery4 のみ) |