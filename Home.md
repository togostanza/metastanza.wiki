Welcome to the metastanza wiki!

* [[MetaStanza開発に関するリンク集]]
* [[MetaStanza Usage]]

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

