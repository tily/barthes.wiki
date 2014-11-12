# barthes

データ駆動 (JSON 形式) のシナリオテスト向けフレームワークです。「バージェス」と読みます。

## こんな感じだ

[Q3](http://tily.hatenablog.com/entry/2014/07/06/204013) という tily が開発した AWS SQS 互換のメッセージキューシステムのテストの例です。  
キュー作成・キュー一覧・メッセージ送信・メッセージ受信ぐらいをテストしています。

```json
["feature", "Q3", [
  ["scenario", "CreateQueue", [
    ["action", "create queue with CreateQueue API", {
      "params": {
        "Action": "CreateQueue",
        "QueueName": "tilytest"
      },
      "expectations": [
        {
          "type": "response_code",
          "value": 200
        },
        {
          "type": "xpath_value",
          "xpath": "//CreateQueueResponse/CreateQueueResult/QueueUrl",
          "value": "http://q3-global.herokuapp.com/*/tilytest"
        }
      ]
    }],
    ["action", "check if that queue is created with ListQueues API", {
      "params": {
        "Action": "ListQueues"
      },
      "expectations": [
        {
          "type": "response_code",
          "value": 200
        },
        {
          "type": "xpath_value",
          "xpath": "ListQueuesResponse/ListQueuesResult/QueueUrl[1]",
          "value": "http://q3-global.herokuapp.com/*/tilytest"
        }
      ]
    }],
    ["action", "send message to that queue with SendMessage API", {
      "params": {
        "Action": "SendMessage",
        "MessageBody": "hello barthes"
      },
      "env": {
        "path": "/*/tilytest"
      },
      "expectations": [
        {
          "type": "response_code",
          "value": 200
        }
      ]
    }],
    ["action", "receive message from that queue with ReceiveMessage API", {
      "params": {
        "Action": "ReceiveMessage"
      },
      "env": {
        "path": "/*/tilytest"
      },
      "expectations": [
        {
          "type": "response_code",
          "value": 200
        }
      ]
    }]
  ]]
]]
```

こんな感じで実行できます。

```shell
# barthes -e example/q3_env.json example/q3_spec.json -q
Q3
        CreateQueue
                #1 create queue with CreateQueue API
                        result: success
                #2 check if that queue is created with ListQueues API
                        result: success
                #3 send message to that queue with SendMessage API
                        result: success
                #4 receive message from that queue with ReceiveMessage API
                        result: success
--------------------------------------------------------------------------------
all: 4, success: 4, failure: 0, error: 0, skipped: 0
```

## こんな人向け

* 受け入れテストを書きたいけど junit や rspec は単体テスト向けなので使いづらい
  * barthes にはシナリオテストという要件に合ったさまざまな便利機能がついています
* 別に cucumber/turlip を使って自然言語で仕様を記述したいわけではない
  * barthes は主に JSON でテストを記述し、拡張は ruby で行うことができます
* テストコードの保守が面倒くさいので最小限に抑えたい
  * barthes なら基本は JSON を修正するだけ、どうしても必要なったら ruby コードを修正するという戦略をとれます
* テストの合否に関わらず、テスト内容の詳細を閲覧したい
  * barthes はデフォルトでテストの詳細情報を標準出力や JUnit 形式の XML に出力します

## 目次

* チュートリアル