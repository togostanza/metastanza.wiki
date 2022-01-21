任意のWebアプリケーションにおいて、MetaStanzaコンポーネントを使う方法を解説しています。MetaStanzaを埋め込むにあたり、ソフトウェアのインストールなどの事前準備は必要ありません。

![showcase](https://user-images.githubusercontent.com/93106621/138676779-a6b8f6a4-14fa-4f03-b08c-aed651b50b57.jpg)

## MetaStanzaをWebアプリケーションに埋め込む

利用するスタンザのヘルプページを開きます。

ヘルプページ上のHTMLコードをコピーし、埋め込み先のアプリケーションのHTMLファイルに貼り付けることで、Webアプリケーション上にMetaStanzaを表示させることができます。

スタンザのHTMLコードはHTML要素のように扱うことができるため、埋め込み時に任意のclassやidを付与することも可能です。

## MetaStanzaに任意のParameters・Stylesを設定する

各スタンザは、スタンザ特有のParameters（パラメータ）とStyles（スタイル）を設定することができます。

設定可能なParametersおよびStylesとして、以下のようなものがあります。

### Parameters（パラメータ）として設定できる値の例

* データソース
* 軸やラベルなどの設定
* パーツ表示の有無・位置

### Styles（デザイン）として設定できる値の例

* 色
* 線の太さ
* 文字スタイル（フォント・サイズ・文字色など）

ParametersおよびStylesは、スタンザのヘルプページから設定することができます。ヘルプページの、「Customize」タブをクリックすると設定画面を開くことができます。

未設定の項目にはデフォルトの値が適用されます。入力・設定した内容は、右側のプレビュー画面に反映されます。

## MetaStanzaに、表示させたいデータを渡す

MetaStanzaに表示させたいデータを渡すためには、以下のParameterを設定します。

### data-url

MetaStanzaに渡すデータのURLを指定します。

※MetaStanzaがGitHub PagesのHTTPSサーバで提供されているため、データ取得用のURLはSSL化（https://〜）されている必要があります。


（例）設定するデータURL
* JSON: https://togostanza.org/metastanza/example.json
* TSV: https://togostanza.org/metastanza/example.tsv
* CSV: https://togostanza.org/metastanza/examplee.csv
* SPARQL Results JSON: https://togostanza.org/sparql?query=”select * where { … }”

### data-type

MetaStanzaに渡すデータ形式を指定します。MetaStanzaにおいて使用できるデータ形式は、以下のとおりです。
  
#### `json` JavaScript Object Notation

```
[
  {
    "key1": "value1-a",
    "key2": "value2-a",
    "key3": "value3-a"
  },
  {
    "key1": "value1-b",
    "key2": "value2-b",
    "key3": "value3-b"
  },
  {
    "key1": "value1-c",
    "key2": "value2-c",
    "key3": "value3-c"
  }
]
```

#### `tsv` Tab-separated values

```
key1  key2  key3  ...
value1-a value2-a value3-a
value1-b value2-b value3-b
value1-c value2-c value3-c
```

#### `csv` Comma-separated values

```
key1,key2,key3,...
value1-a,value2-a,value3-a
value1-b,value2-b,value3-b
value1-c,value2-c,value3-c
```

#### `sparql-results-json` SPARQL 1.1 Query Results JSON Format

```
{
  "head": {
    "link": [],
    "vars": [
      "key1",
      "key2",
      "key3"
    ]
  },
  "results": {
    "distinct": false,
    "ordered": true,
    "bindings": [
      {
        "key1": {
          "type": "typed-literal",
          "datatype": "http://www.w3.org/2001/XMLSchema#string",
          "value": "value1-a"
        },
        "key2": {
          "type": "uri",
          "value": "http://example.org/value2-a"
        },
        "key3": {
          "type": "typed-literal",
          "datatype": "http://www.w3.org/2001/XMLSchema#integer",
          "value": "value3-a"
        }
      },
      {
        "key1": {
          "type": "typed-literal",
          "datatype": "http://www.w3.org/2001/XMLSchema#string",
          "value": "value1-b"
        },
        "key2": {
          "type": "uri",
          "value": "http://example.org/value2-b"
        },
        "key3": {
          "type": "typed-literal",
          "datatype": "http://www.w3.org/2001/XMLSchema#integer",
          "value": "value2-c"
        }
      },
      {
        "key1": {
          "type": "typed-literal",
          "datatype": "http://www.w3.org/2001/XMLSchema#string",
          "value": "value1-c"
        },
        "key2": {
          "type": "uri",
          "value": "http://example.org/value2-c"
        },
        "key3": {
          "type": "typed-literal",
          "datatype": "http://www.w3.org/2001/XMLSchema#integer",
          "value": "value3-c"
        }
      }
  ]
 }
}
```

## MetaStanzaの表データにおけるカラムの設定をする

MetaStanzaの[Pagination table](https://togostanza.github.io/metastanza/pagination-table.html)において、表データのカラムの設定をするためには「columns」のParameterを設定します。

columnsは、以下のようにJSON形式で設定します。

```
[
  {
    "id": "id",
    "label": "Accession",
    "link": "uniprot",
  },
  {
    "id": "mnemonic",
    "label": "Mnemonic"
  },
  {
    "id": "name",
    "label": "Proteinname",
    "escape": false
  },
  {
    "id": "mass",
    "label": "Mass",
    "type": "number"
  },
  {
    "id": "location_name",
    "label": "Subcellularlocation",
    "link": "location_uniprot",
    "type": "category",
    "rowspan": true
  }
]
```

各オブジェクトが、ひとつのカラムに該当します。

Pagination tableにおいて上記のようにカラムを指定した場合、以下のように表示されます。

columnsに設定するJSONをカスタマイズすることで、以下の項目を指定することができます。

### カラムの表示順番

オブジェクトが記載された順番で、Pagination tableのカラムが並びます。

### 各カラムの設定

Pagination tableの各カラムにおいて、以下の項目を設定することができます。

* `id` （必須）
  * 該当のカラムに割り当てたいプロパティのKey名を記載します。
* `label` （必須）
  * カラムの表示名を記載します。
* `link` （任意）
  * カラムの文字上にリンクを貼りたい場合に設定します。リンク情報を持つプロパティのKey名を記載します。
* `target` （任意）
  * カラムにリンクを貼る場合の、target属性を設定することができます。
    * `_blank`	：常に名前無しのウィンドウを新規に開いて、そこに表示します。
    * `_self`	：自分自身のウィンドウ(フレーム)に表示します。
    * `_top`	：ウィンドウがフレームに分割されていれば、分割を全て解除して、そこに表示します。
    * `_parent`	：ウィンドウがフレームに分割されていれば、1段だけ分割を解除して、その親フレームに表示します。
* `class` （任意）
  * カラムに任意のclass名を付与したい場合に、そのclass名を設定します。
* `type` （任意）
  * カラムのデータ型を記載します。指定できるデータ型は以下のとおりです。指定されるデータ型に応じて、カラムごとの検索 UIが適切なものに変わります。
    * 文字列 (デフォルト)
       * typeが記載されていない場合は、文字列データとして解釈されます。文字列データが格納されるカラムの検索UIは、以下のようなテキスト検索になります。
    * `number` 数値
       * 数値データが格納されるカラムの検索UIは、以下のように数値の範囲指定可能なスライダーになります。テキストによって範囲指定を行うこともできます。
    * `category` カテゴリカルデータ
       * カテゴリーの集まりからなるデータが想定される場合など、カテゴリカルデータの場合に指定します（例：血液型、性別など）。カテゴリカルデータが格納されるカラムにおいては、以下のようにチェックボックスによるフィルター機能が使用できます。
* `escape` （任意）
  * カラムのテキストをエスケープする・しないをbooleanによって設定します。
    * 該当カラムのテキストをhtmlタグとして解釈させたい場合、falseを記載します。
    * escapeが指定されていないカラムは、デフォルト値のtrueが適用されます。
* `rowspan` （任意）
  * 任意のカラムにおいて、同じ値が上下に並ぶ際にセルを結合することができます。
    * セルの結合（rowspan）する・しないをbooleanで設定します。rowspanが指定されていないカラムは、デフォルト値のfalseが適用されます。
* `lineClamp`（任意）
  * カラムの文字を省略したい場合に設定します。最大行数を指定し、省略箇所は「…」クリックで開閉できます。
* `charClamp`（任意）
  * カラムの文字を省略したい場合に設定します。最大文字数を指定し、省略箇所は「…」クリックで開閉できます。
* `align`（任意）
  * 任意のカラムにおいて、横方向の配置を設定できます。
    * 左揃え（デフォルト）
    * `center`	：中央揃え
    * `right`	：右揃え
* `fixed`
  * 固定したいカラム数を指定できます。指定した場合、一番左から指定した数分のカラムが固定されます。
* `sprintf`（任意）
  * 指定に合わせて目的のフォーマットに変換したい場合に設定します。詳細な設定項目は[こちら](https://www.npmjs.com/package/sprintf-js)をご確認ください。

## MetaStanzaのTree使用データ

MetaStanzaのTreeにおけるデータは、以下のように**親nodeを示すプロパティ**、および**nodeを表す一意のプロパティ**の情報を含む必要があります。

以下のサンプルデータでは、”parent”が親node、”id”が自身のnodeとなります。

rootとなるnodeは親nodeを持たないため、rootの情報をもつオブジェクトには親nodeのプロパティは必要ありません。

rootとなるnodeのオブジェクト


ヘルプページのParametersよりnode、およびparent-nodeに該当するプロパティのkeyを設定することで、任意のプロパティを「自身のnode」および「親node」に割り当てることができます。
