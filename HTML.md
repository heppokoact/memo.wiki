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

# viewport

```html
<meta name="viewport" content="width=device-width,initial-scale=1">
```

viewportを使用すると、画面の描画がwidthで指定した幅で行われるようになる。document.documentElement.clientWidthが実際の端末の幅にかかわらずwidthで指定した幅を返すようになるし、メディアクエリもwidthで指定した幅で動作する。もしこの幅が端末の幅と異なる場合、描画結果を拡大・縮小したものが画面に表示される。  
スマホの場合はwidth=device-widthとしていても実際の端末の幅ではなく、360とか580といったスマホっぽい数字を返すとのこと。

## 参考

[もう逃げない。HTMLのviewportをちゃんと理解する - Qiita](https://qiita.com/ryounagaoka/items/045b2808a5ed43f96607)

# Cookie

## Secureディレクティブについて

SecureディレクティブをつけたCookieはhttps接続の場合にのみサーバーに送信される。httpでもサーバーからローカルには送信されることに注意。

## サブドメイン間でCookieを共有

```
;domain=example.com
```