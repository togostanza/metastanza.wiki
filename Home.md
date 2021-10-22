Welcome to the metastanza wiki!

## 2021年度のTODO

Slack https://sparqlthon.slack.com/archives/C01BMU5BX7S/p1632271888077400 から、要優先順位などを整理追記
+ 藤澤さんの要望 https://sparqlthon.slack.com/archives/C01BMU5BX7S/p1633077535032200


### 可視化パターン

TODO

* 地図
  * 緯度経度 Coordmap
  * 地域名 Namedmap
* 時系列
  * Timeseries
* グラフ
  * Forcegraph
  * Sankey
  * Circos/Chord
* ツリー
  * Treemap (zoom)
  * Sunburst
  * Column tree (オントロジーにも対応)
  * 下位階層のLazyな（遅延）取得
  * 上位階層のオンデマンド取得
  * 文字列検索（カラムブラウザ）
* ベン図
  * 1〜5集合くらい
* チャート
  * Population Pyramid
  * Heatmap
  * エラーバー対応
* テキスト
  * pending: TeX/MathML (数式)
  * 行番号
  * 長い文字列の省略表示
* その他
  * p5.js
  * three.js
  * イベント連携機能

DONE

* 表
  * Pagenation table (データ一度に取得）
  * Scroll table（オンデマンド取得）
  * Hash table（1件だけのデータ）
* グラフ
  * Barchart (縦積み上げ・横並列）
  * Piechart
  * Linechart
  * Scatterplot
* 階層
  * Tree
* テキスト
  * Text
    * 済：Markdown
    * 済：シンタックスハイライト
  * Scorecard

### 機能

TODO

* ドキュメントの整備！
  * Tree, Graph形式のJSONの受け入れられる規約をドキュメント化
* テーブル
  * Elastic search API でページネーションに対応する例 (scroll table なのか pagenation tableなのかも含め）
* ツリー
  * TreeでrootノードのIDを指定してサブツリーだけ扱いたい
  * Treeのリーフのsizeを反映
* イベント
  * イベント連携で選んだ棒グラフをハイライトする機能を作り、それを流用して、特定の値以上の棒をハイライトするなどしてみたい
  * 棒グラフをクリックするとURLに飛ばせる機能がほしい、円グラフのパイをクリックしたら表に反映させたい
* デフォルトでチャートを埋め込んだときにチャート下部に余白がかなり多い

* bar chart, line chartでx-labelが90度回転画デフォルトじゃなかったり
* bar chartはOKなのにline chartでx-labelを回転すると文字の位置がずれている
* scatter plotで値の範囲に関係なく原点が0だったり
* pagenation tableでfixed-columns増やすと表示でなくなったり（説明も要改訂）固定カラムの上部CSSが1pxくらいずれてたり（意図的？）
* 数値カラムの指定だけでも全カラムJSON書かなきゃいけないのは面倒だなぁとやっと実感したり
* 設定画面でオプションの並びがメタスタンザ毎に揃ってなかったり
* インフォボタンとダウンロードボタンがまだマージされてなかったり
* あとTSVに対応しているとはいえ、wideではなくtidy (long)な表データを期待しているのは、カジュアルなユーザにはしんどいかも
  * 例えば、2カラム目〜13カラム目に1月〜12月のデータが入っているような時系列TSVとか作りがちだけどmonthというカラムを作るほうが良かったり

DONE

* 済：行・列: 固定行数を指定したい
* 済：カラムごとの検索でポップアップが良いかプルダウン位置に出るのが良いか検討
* 済：カテゴリ検索でClearすると検索条件のプルダウンが表示されないバグ
* 済：表でrowspanオプション対応
* 済：CSSの置き場所を公開用URLに変更

## バグ報告

Issues に移行したい

* https://sparqlthon.slack.com/archives/C01BMU5BX7S/p1633056282026300

## ドキュメント

* https://docs.google.com/document/d/1nqmkXXKmEPScdiTTyMVkOH1ovtSgdXDtAdCdN3OzZ6Y/edit#
  * → このレポジトリで Markdown 化する

## MetaStanzaが対応するデータ構造

* https://github.com/togostanza/togostanza-data

↑ ここにマージする

```js
{
  "head": {
    "vars": [ "key1", "key2", "key3", "key4", "key5", ... ],
    "labels": [ "Key 1", "Key 2", "Key 3", "Key 4", "Key 5", ... ],  // optional
    "order": [ 0, 1, 2, -1, 4, 3, ... ],                             // optional (display:none for -1)
    "href": [ null, null, "key4", null, null, ... ]                  // optional => <a href="val1-4">va1-3</a>
    "rowspan": [ false, true, true, true, false, ... ]               // optional 
  },
  "body": [
    {
      "key1": { "value": "val1-1", "type": "uri|literal", "datatype": "integer" },
      "key2": { "value": "val1-2", "type": "uri|literal", "datatype": "integer" },
      "key3": { "value": "val1-3", "type": "uri|literal", "datatype": "integer" },
      "key4": { "value": "val1-4", "type": "uri|literal", "datatype": "integer" },
      "key5": { "value": "val1-5", "type": "uri|literal", "datatype": "integer", "html": "<div class=\"foo-style\">val1-5</div>" },
        :
    }, {
      "key1": { "value": "val2-1", "type": "uri|literal", "datatype": "integer" },
      "key2": { "value": "val2-2", "type": "uri|literal", "datatype": "integer" },
      "key3": { "value": "val2-3", "type": "uri|literal", "datatype": "integer" },
      "key4": { "value": "val2-4", "type": "uri|literal", "datatype": "integer" },
      "key5": { "value": "val2-5", "type": "uri|literal", "datatype": "integer", "html": "<div class=\"foo-style\">val2-5</div>" },
        :  
     },
        :
  ]
}
```


```js
function format_sparql_json(res) {
  return {
    "head": res.head,
    "body": res.results.bindings
  }
}
```

```js
function keyword_search(json, kw, cols = false) {
  results = []
  for row in json {
    for col in row {
      // if (! cols.include?(col) { continue }
      if col.value.match(/kw/) {
        results.push(row)
      }
    }
  }
  return results
}
```

