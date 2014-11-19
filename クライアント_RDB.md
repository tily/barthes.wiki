RDB クライアントとして MySQL/PostgreSQL が利用できます。

* Barthes::Client::Mysql
* Barthes::Client::Pgsql

現状は SQL を実行するぐらいしかできません。
(アサーション機能・キャッシュ機能は利用できません。)

下記は MySQL の DB サーバーに接続し、CREATE TABLE 文を実行する例です。

```json
[
        "action",
        "create table",
        {
                "env": {
                        "client_class": "Barthes::Client::Mysql",
                        "host": "(ここに IP アドレスまたはホスト名を書く)",
                        "username": "myusername",
                        "password": "mypassword",
                        "database": "mydatabase"
                },
                "params": {
                        "query": "CREATE TABLE IF NOT EXISTS test (id int, text varchar(3))"
                }
        }
]
```