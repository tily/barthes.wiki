Welcome to the barthes wiki!

## brainstorming

* コンセプトは「シナリオテストランナー」
* 用語どうする？
  * rspec っぽい describe/context/it/before/after
  * cucumber っぽい feature/scenario/given/then/when
    * feature と scenario だけ採用したい
      * トップレベルが feature
      * feature の中に scenario を含むことができ、scenerio は scenario または it を含むことができる
        * it は rspec っぽいので何か別の用語を考えたい
* rspec の問題
  * シナリオテストは失敗したら途中で止まってほしいけど、rspec のテストを途中でとめるためには it の中に書くことになってゴチャゴチャしてしまう
  * 「1 続きのテストです」というのを DSL で表現できるとよい。scenario?
* 言語内 DSL
* it 間のデータの受け渡し
* 途中から実行した場合でも、前のテストの値を引き継げる
* reporter とかめんどそう
* junit 形式でテスト結果を出力したい
* プレイヤーのようなインタフェース
  * pause, start, 途中からスタート
  * 特定のシナリオだけプレイ
* rspec のマッチャだけ使いたい
* 下記は別プロジェクト
  * データ駆動 (ミニマムな JSON データ)
  * レスポンス形式 (XML, JSON)