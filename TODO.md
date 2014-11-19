* 優先度高
  * テストを書く
  * -m or --mail でメール用リポーター
  * 途中でキャッチできない例外 (?) が発生した場合に、barthes-cache.json がダンプされない
  * max_loop で途中で失敗させたい
  * expectations 実装用の DSL
  * action 毎の実行時間の記録、および junit xml への反映
  * Ctrl-C 押下時の挙動
  * テストサマリーの数がおかしいことがある
  * 失敗しても最後まで skipped で実行する --all オプション (必要？)
  * or 表現
  * ライブラリの読み込み
  * scenario にも env や expectations を指定できるようにしたい
  * テスト作成支援ツール
  * NIFTYCloud のリポジトリに移管したい
* 優先度低
  * json schema
  * action/scenario へのタグづけ
* 保留
  * ほんとに expectations でいいか？
  * あらかじめ番号を最後まで数えるように
* 完了
  * テストのサマリー (成功数とか失敗数とか)
  * before_*, after_* フックから num 引数をとる (json 自体に含めるようにしたい)
  * to オプションがちゃんと動くようにする
  * action のステータスをちゃんとさせる (success, failure, error, skipped)
  * テストのアサーションに strftime を埋め込めるように
  * 標準 HTTP クライアント (作れたらチュートリアルも書く)