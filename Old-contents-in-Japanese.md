# 備忘録

* 2022年度の計画
  * 共通 TODO
   * ELIXIR BHでのコンサル、必要ならスタンザ修正
  * DBCLS TODO
    * togostanza-data
    * metastanza-develの各スタンザごとの残TODO整理
      * ClickUpからも拾う
      * 機能性の確認
      * パラメータの確認
      * デザインの確認
    * metastanza-develの完成度のチェック
  * PENQE TODO
    * ELIXIR BHで追加要望があれば追加スタンザ開発
    * metastanza-develのスタンザの完成
    * 納品までにレポジトリのリネーム・整理
* 次年度の計画
  * MetaStanzaでフルスペックのアプリを作ってみる
  * 入力系のMetaStanza？
    * MetaStanzaを組み合わせるコンポーザー的なアプリも

## その他

* [[MetaStanza Usage in Japanese]]

MetaStanza開発に際し、確認するリンクをまとめています。

全体共有が必要なものは、こちらのWikiに集約していければと思います。

## レポジトリ構成

* https://github.com/togostanza/togostanza TogoStanza本体
  * 主にえにしさん
* https://github.com/togostanza/metastanza TogoStanzaを用いたNoÇodeの可視化
  * 主にPENQEさん
* https://github.com/togostanza/togostanza-utils 共通機能のライブラリ化
  * 主にえにしさん、あとイベント関係もこちら？
* https://github.com/togostanza/togostanza-data 共通データ形式のドキュメントとサンプルデータ整備
  * DBCLS側が頑張るべきところ
* https://github.com/togostanza/togostanza-themes 共通デザインのCSS整備
  * 主にPENQEさん
* https://github.com/togostanza/openstanza コミュニティ開発のTogoStanza
  * 誰でも
* https://github.com/togostanza/netastanza おもろいネタ募集
  * 誰でも

## 開発中のスタンザ

* [togostanza/metastanzaリポジトリ](https://github.com/togostanza/metastanza)
* [github pages](https://togostanza.github.io/metastanza/)

こちらに随時開発中のスタンザを更新していく

## サンプルデータ

* [SPARQlist](http://togostanza.org/sparqlist/)


## 開発に際するタスク

* [Clickup Lists:MetaStanza](https://app.clickup.com/908008/v/b/sh/2)

発生したタスクはClickupに記載 → 順次対応していく
  
## その他情報

* [（スプレッドシート）MetaStanza 可視化リストアップ](https://docs.google.com/spreadsheets/d/14zIccn1F_yOrLJlODRwF32kkuERNe4ZnnQj211caX1w/edit#gid=994423340
)
* ※上記スプレッドシートの[タブ：共通スタイル](https://docs.google.com/spreadsheets/d/14zIccn1F_yOrLJlODRwF32kkuERNe4ZnnQj211caX1w/edit#gid=1540051440)に追加したCSS-variable、parameterを記載

* [（Google Drive）MetaStanza-PENQE](https://drive.google.com/drive/folders/1VPCzrd4BCUrYn8mrVoAoy4LT17H6kQdy
)
Google系のドキュメント・シートなどはこちらに集約


## 2021年度のTODO

* [ClickUp](https://app.clickup.com/908008/v/f/7999845) に移動

## バグ報告

Issues に移行したい

* https://sparqlthon.slack.com/archives/C01BMU5BX7S/p1633056282026300

## MetaStanzaが対応するデータ構造

* https://github.com/togostanza/togostanza-data
  * → このレポジトリに標準データ形式のサンプルを整備、ドキュメント化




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
