Welcome to the metastanza wiki!

* [[MetaStanza開発に関するリンク集]]
* [[MetaStanza Usage]]

## 2021年度のTODO

### 可視化パターン

* NoCodeで必要十分なことができるのがMetaStanza
* Vegaで簡単に済ませられないものはD3.jsの機能を活用していく
  * scaleなど

優先開発

* Column tree
  * オントロジーを眺めるなどカラムブラウザとしての機能は完成
  * 選択されているものをeventとして発火するようにしたい
    * 複数選択は可能か？ → チェックボックスをつければいける(Shift+Click)
  * 下位階層のLazyな（遅延）取得
  * 上位階層のオンデマンド取得
  * 文字列検索（カラムブラウザ）
  * 本来は tree (dendrogram) で開いたところにハイライトがつくようなUIを使うのがよさそう
* Treemap (zoom)
  * ツリー形式のデータをどのようなJSONで標準化するか↑のカラムブラウザやデンドログラムと合わせて整理する必要あり
  * 例: http://togostanza.org/dist/metastanza/treemap/help.html
  * 例: http://togostanza.org/dist/metastanza/treemapzoom/help.html
* Sankey (大塚さん)
  * グラフ形式のデータをどのようなJSONで標準化するか決める必要あり
* Circos/Chord diagram
  * グラフ形式だけどデータ型はテーブル？
  * Banish the spreadsheet http://mkweb.bcgsc.ca/tableviewer/
  * Circos is an interactive process https://training.galaxyproject.org/training-material/topics/visualisation/tutorials/circos/tutorial.html
* ベン図
  * 1〜5集合くらい
  * データ形式について
    * 仮で[TogoGenome使用のデータ](http://togogenome.org/sparql-app?query=DEFINE%20sql%3Aselect-option%20%22order%22%0APREFIX%20rdf%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX%20up%3A%20%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fcore%2F%3E%0APREFIX%20tax%3A%20%3Chttp%3A%2F%2Fpurl.uniprot.org%2Ftaxonomy%2F%3E%0APREFIX%20db%3A%20%3Chttp%3A%2F%2Fpurl.uniprot.org%2Fdatabase%2F%3E%0ASELECT%20%3Forgs%20(COUNT(%3Forgs)%20AS%20%3Fcount)%0AWHERE%20%7B%0A%20%20SELECT%20%3Flabel%20(GROUP_CONCAT(REPLACE(STR(%3Ftax)%2C%20tax%3A%2C%20%22%22)%20%3Bseparator%3D%22%2C%20%22)%20AS%20%3Forgs)%0A%20%20WHERE%20%7B%0A%20%20%20%20SELECT%20DISTINCT%20%3Flabel%20%3Ftax%0A%20%20%20%20FROM%20%3Chttp%3A%2F%2Ftogogenome.org%2Fgraph%2Funiprot%3E%0A%20%20%20%20WHERE%20%7B%0A%20%20%20%20%20%20VALUES%20%3Ftax%20%7B%20tax%3A9606%20tax%3A10090%20tax%3A10116%20tax%3A7955%20%7D%0A%20%20%20%20%20%20%3Fup%20up%3Aorganism%20%3Ftax%20.%0A%20%20%20%20%20%20%3Fup%20rdfs%3AseeAlso%20%3Flink%20.%0A%3Flink%20up%3Adatabase%20db%3APfam%20.%0A%3Flink%20rdfs%3Acomment%20%3Flabel%20.%0A%20%20%20%20%7D%0A%20%20%20%20ORDER%20BY%20%3Ftax%0A%20%20%7D%0A%7D%0AORDER%20BY%20DESC(%3Fcount))を使用していますが、ベン図スタンザにて想定するデータは以上のようなものでよろしいでしょうか？（[TogoGenome](http://togogenome.org/compare)）（[使用URL](https://c-nakashima.github.io/metastanza-dev-test/venn.sparql.json)）
  * Venn.js
    * ベン図を描く際のD3.jsのプラグイン Venn. js（https://github.com/benfred/venn.js/）を使用しても良いかなと思ったのですが、いかがでしょうか。
    * ベン図の配置などを自動でよしなに描画、線や色などのスタイル、イベントなどは、d3で自由に描画できるよう？です。
    * 該当ClickUP：https://app.clickup.com/t/9qw6vr
  * 例: https://sparqlthon.slack.com/archives/C01BMU5BX7S/p1629712653091000

TODO

* 地図
  * 緯度経度 Coordmap
  * 地域名 Namedmap
  * 世界地図の国コード指定に、国名指定も加えたいか
  * 各国の地図の整備
  * 参考： Nextstrain https://nextstrain.org/community/kkosaki/ncov/japan
* 時系列
  * Timeseries
* グラフ
  * Forcegraph
* ツリー
  * Sunburst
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
* OpenStanza
  * Manhattan-plot

### 機能

TODO

* ドキュメントの整備！
  * Tree, Graph形式のJSONの受け入れられる規約をドキュメント化
  * Table型のcolumnsオプションの詳細
    * escape
    * rowspan
    * target
    * class
    * line-clamp
    * significant-digits, exponent-digits → sprintf?
    * 画像にリンクを張りたい、画像の大きさを決めたい → escape で対応する
  * ハンバーガーメニュー項目の設定方法
    * 現状: SVG/PNG, Divider, About
    * 可能性: CSV/TSV/JSON 相互変換？
* ローディングアイコン
  * データロード時間が長いものがある (TogoDX)
* テーブル
  * Elastic search API でページネーションに対応する例 (scroll table なのか pagenation tableなのかも含め）
  * significant-digits, exponent-digits の sprintf 化による、小数と整数の混在時の望まれない桁数省略問題の解決 (precision)
    * https://docs.ruby-lang.org/ja/latest/doc/print_format.html
    * https://docs.ruby-lang.org/en/3.0.0/Kernel.html#method-i-sprintf
    * https://www.npmjs.com/package/sprintf-js
    * https://qiita.com/akinomyoga/items/ccd58731743aa37e0538
  * char-clamp 長い文字列の文字数での省略指定
* ツリー
  * TreeでrootノードのIDを指定してサブツリーだけ扱いたい
  * Treeのリーフのsizeを反映
  * 下位階層のデータをAJAXでAPIから取得する仕様の検討
* イベント
  * 部分再描画について開発中
  * イベント連携で選んだ棒グラフをハイライトする機能を作り、それを流用して、特定の値以上の棒をハイライトするなどしてみたい
  * 棒グラフをクリックするとURLに飛ばせる機能がほしい、円グラフのパイをクリックしたら表に反映させたい
  * テーブルの中にチェックボックスを作りたい
  * どのように標準化するか
    * Observable https://observablehq.com/
    * Pluto https://github.com/fonsp/Pluto.jl
    * The purpose of visualization is insight, not pictures (Ben Shneiderman) https://medium.com/@mbostock/a-better-way-to-code-2b1d2876a3a0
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
* 藤澤さんより
  * Hash tableで、値が配列の場合、値にHTMLタグがある場合、値が、ハッシュの配列の場合に表示させる方法は？
    * data-url: https://gist.githubusercontent.com/tfuji/315bbf686b6f914d55f9821af28803be/raw/f4b42575af26173033c9398656631e0b7016375e/MTBKS1.json
    * columns: `[ {“id”: “handling_type”, “label”:“type”},  {“id”: “project_id”,“label”:“id”}, {“id”: “project_label”, “label”:“name”},{“id”: “description”},{“id”:“taxonomy_names”},{“id”:“files”},{“id”:“samples”}]`
  * → HTML は `escape: false` を指定すればOK
  * → 値が配列およびハッシュの配列の場合は現状で未対応

DONE

* 済：行・列: 固定行数を指定したい
* 済：カラムごとの検索でポップアップが良いかプルダウン位置に出るのが良いか検討
* 済：カテゴリ検索でClearすると検索条件のプルダウンが表示されないバグ
* 済：表でrowspanオプション対応
* 済：CSSの置き場所を公開用URLに変更
* 済：Tableのline-clamp
* 済:Tableのsignificant-digits, exponent-digits

## バグ報告

Issues に移行したい

* https://sparqlthon.slack.com/archives/C01BMU5BX7S/p1633056282026300

## MetaStanzaが対応するデータ構造

* https://github.com/togostanza/togostanza-data
  * → このレポジトリに標準データ形式のサンプルを整備、ドキュメント化

## ドキュメント

### Usage-MetaStanza
任意のWebアプリケーションにおいて、MetaStanzaコンポーネントを使う方法を解説しています。MetaStanzaを埋め込むにあたり、ソフトウェアのインストールなどの事前準備は必要ありません。

#### MetaStanzaをWebアプリケーションに埋め込む
利用するスタンザのヘルプページを開きます。
![img2](https://user-images.githubusercontent.com/93106621/139357699-55ccd04f-46db-4ddf-8543-592e552f3879.jpg)

ヘルプページ上のHTMLコードをコピーし、埋め込み先のアプリケーションのHTMLファイルに貼り付けることで、Webアプリケーション上にMetaStanzaを表示させることができます。
![img3](https://user-images.githubusercontent.com/93106621/139358191-d9690640-0a6d-47f0-9bc6-9b80babf2d8c.jpg)

スタンザのHTMLコードはHTML要素のように扱うことができるため、埋め込み時に任意のclassやidを付与することも可能です。

#### MetaStanzaに任意のParameters・Stylesを設定する
各スタンザは、スタンザ特有のParameters（パラメータ）とStyles（スタイル）を設定することができます。

設定可能なParametersおよびStylesとして、以下のようなものがあります。

* **（例）Parameters（パラメータ）として設定できる値**
  * データソース
  * 軸やラベルなどの設定
  * パーツ表示の有無・位置
* **（例）Styles（デザイン）として設定できる値**
  * 色
  * 線の太さ
  * 文字スタイル（フォント・サイズ・文字色など）

ParametersおよびStylesは、スタンザのヘルプページから設定することができます。ヘルプページの、「Customize」タブをクリックすると設定画面を開くことができます。
![img6](https://user-images.githubusercontent.com/93106621/139358971-99167a32-b6cf-4e86-9109-8d51df921e52.png)

未設定の項目にはデフォルトの値が適用されます。
入力・設定した内容は、右側のプレビュー画面に反映されます。

#### MetaStanzaに、表示させたいデータを渡す
MetaStanzaに表示させたいデータを渡すためには、以下のParameterを設定します。

* **data-url**
MetaStanzaに渡すデータのURLを指定します。
※MetaStanzaがGitHub PagesのHTTPSサーバで提供されているため、データ取得用のURLはSSL化（https://〜）されている必要があります。

  （例）設定するデータURL
  * JSON: https://togostanza.org/metastanza/example.json
  * TSV: https://togostanza.org/metastanza/example.tsv
  * CSV: https://togostanza.org/metastanza/examplee.csv
  * SPARQL Results JSON: https://togostanza.org/sparql?query=”select * where { … }”

* **data-type**
MetaStanzaに渡すデータ形式を指定します。
MetaStanzaにおいて使用できるデータ形式は、以下のとおりです。
  
  * JSON: json

  * TSV: tsv

  * CSV: csv

  * SPARQL Results JSON: sparql-results-json


#### MetaStanzaの表データにおけるカラムの設定をする[Pagination table](https://togostanza.github.io/metastanza/pagination-table.html)
MetaStanzaのPagination
tableにおいて、表データのカラムの設定をするためには「columns」のParameterを設定します。

columnsは、以下のようにJSON形式で設定します。

各オブジェクトが、ひとつのカラムに該当します。

Pagination tableにおいて上記のようにカラムを指定した場合、以下のように表示されます。

columnsに設定するJSONをカスタマイズすることで、以下の項目を指定することができます。


* **カラムの表示順番**
オブジェクトが記載された順番で、Pagination tableのカラムが並びます。

* **各カラムの設定**
Pagination tableの各カラムにおいて、以下の項目を設定することができます。
  * **id（必須）**
  該当のカラムに割り当てたいプロパティのKey名を記載します。
  * **label（必須）**
  カラムの表示名を記載します。
  * **link（任意）**
  カラムの文字上にリンクを貼りたい場合に設定します。
リンク情報を持つプロパティのKey名を記載します。
  * **target（任意）**
  カラムにリンクを貼る場合の、target属性を設定することができます。
_blank	：常に名前無しのウィンドウを新規に開いて、そこに表示します。
_self	：自分自身のウィンドウ(フレーム)に表示します。
_top	：ウィンドウがフレームに分割されていれば、分割を全て解除して、そこに表示します。
_parent	：ウィンドウがフレームに分割されていれば、1段だけ分割を解除して、その親フレームに表示します。
  * **class（任意）**
  カラムに任意のclass名を付与したい場合に、そのclass名を設定します。
  * **type（任意）**
  カラムのデータ型を記載します。
指定できるデータ型は以下のとおりです。指定されるデータ型に応じて、カラムごとの検索 UIが適切なものに変わります。

    * **文字列 (デフォルト)**
typeが記載されていない場合は、文字列データとして解釈されます。
文字列データが格納されるカラムの検索UIは、以下のようなテキスト検索になります。
![マスクグループ 23](https://user-images.githubusercontent.com/93106621/139360769-209dc246-68bc-4594-9e53-13a68fe3a44f.png)
    * **数値（number）**
    数値データが格納されるカラムの検索UIは、以下のように数値の範囲指定可能なスライダーになります。テキストによって範囲指定を行うこともできます。
![マスクグループ 22](https://user-images.githubusercontent.com/93106621/139360938-57eb7777-4347-46ce-8a31-82a4f03c29ee.png)
    * **カテゴリカルデータ（category）**
カテゴリーの集まりからなるデータが想定される場合など、カテゴリカルデータの場合に指定します。（例：血液型、性別など）
カテゴリカルデータが格納されるカラムにおいては、以下のようにチェックボックスによるフィルター機能が使用できます。
![マスクグループ 24](https://user-images.githubusercontent.com/93106621/139361183-4938286b-d915-4d6a-ac1e-7acf1a709f5e.png)

  * **escape（任意）**
  カラムのテキストをエスケープする・しないをbooleanによって設定します。
該当カラムのテキストをhtmlタグとして解釈させたい場合、falseを記載します。
escapeが指定されていないカラムは、デフォルト値のtrueが適用されます。

  * **rowspan（任意）**
任意のカラムにおいて、同じ値が上下に並ぶ際にセルを結合することができます。
セルの結合（rowspan）する・しないをbooleanで設定します。rowspanが指定されていないカラムは、デフォルト値のfalseが適用されます。
![09](https://user-images.githubusercontent.com/93106621/139361720-ea4ad6bb-bcd2-4fe1-8ed4-78ab05d6d81a.png)


#### MetaStanzaのTree使用データ（Tree）
MetaStanzaのTreeにおけるデータは、以下のように**親nodeを示すプロパティ**、および**nodeを表す一意のプロパティ**の情報を含む必要があります。

以下のサンプルデータでは、”parent”が親node、”id”が自身のnodeとなります。

rootとなるnodeは親nodeを持たないため、rootの情報をもつオブジェクトには親nodeのプロパティは必要ありません。

rootとなるnodeのオブジェクト


ヘルプページのParametersよりnode、およびparent-nodeに該当するプロパティのkeyを設定することで、任意のプロパティを「自身のnode」および「親node」に割り当てることができます。
![tree-data](https://user-images.githubusercontent.com/93106621/139361929-d3d7bdbf-51d1-4038-b73c-a66ab3328070.jpg)


### 古いゴミ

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

