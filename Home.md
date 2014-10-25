Welcome to the barthes wiki!

## brainstorming

* コンセプトは「シナリオテストランナー」
* 用語どうする？
  * rspec っぽい describe/context/it/before/after
    * こっちで
  * cucumber っぽい feature/scenario/given/then/when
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