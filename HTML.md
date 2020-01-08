# theme-color

```
<meta name="theme-color" content="#000000">
```

スマホブラウザ等に対し画面上部のバーの色を指定できる。

# OGP(Open Graph Protocol)

FacebookやtwitterなどSNSでシェアする際に表示する情報を指示できる。

# URLの正規化

```
<link rel="canonical" href="...">
```

検索エンジンに対し、このタグのあるページをhrefで指定したURLでインデックスするように指示する。
クエリーパラメータ等が異なる場合でも同じページにインデックスさせることができる。

# rel=next/prev

```
<link rel="next" href="...">
```

検索エンジンに対しこのページが続き物のページであること、その中のどの位置であるかを知らせる。
検索エンジンはトップページを重要なページとみなす。
Googleはサポートを終了した。

# crossorigin属性

crossorigin属性を指定しない場合はCORSを使用しない。 ← どういう意味？  
crossorigin="anonymous"の場合は認証情報を送信しない。その結果リクエスト先のサイトから認証を求められる。  
crossorigin="use-credencials"の場合は認証情報を送信する。  
認証情報というのはセッションクッキーの情報。

https://github.com/vaadin/flow/issues/6560

## safariの場合

linkタグやscriptタグでもcrossorigin属性を設定しないとそのリソースの取得をブロックし、下記のようなメッセージをコンソールに出力する。

```
Blocked https://... from asking for credentials because it is a cross-origin request.
```
