# 罠
## XMLから配列への変換
```php
json_decode(json_encode(simplexml_load_string($xml)), true);
```
要素数が1個の場合、配列にならない。
```xml
<books>
  <book>リーダブルコード</book>
</books>
```
```json
{"book": "リーダブルコード"}
```

要素数が複数個の場合、配列になる。
```xml
<books>
  <book>リーダブルコード</book>
  <book>DomainDrivenDesign</book>
</books>
```
```json
{"book": ["リーダブルコード", "DomainDrivenDesign"]}
```
simplexml_load_stringだけして要素をXPathで取り出すのが幸せかもしれない。