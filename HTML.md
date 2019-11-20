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
