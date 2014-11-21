[[クライアント_HTTP]]の拡張版で、AWS 互換 API へアクセスするための認証処理が集約されています。
内部的には [ace-client](https://github.com/tily/ace-client) を利用しています。

* Barthes::Client::AceQuery2
* Barthes::Client::AceQuery3
* Barthes::Client::AceQuery4

## 共通環境変数

(TODO: 必須・オプションの区別)

* 必須
  * endpoint
  * access_key_id
  * secret_access_key
* オプション
  * access_key_id_key
  * path
  * use_ssl
  * response_format
  * http_method
  * timeout
  * signature_method

## AceQuery2

## AceQuery3

* オプション
  * authorization_key
  * authorization_prefix
  * nonce

## AceQuery4

* 必須
  * service
  * region
  * host