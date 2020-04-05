# 単位

| 単位 | 説明 |
| ---- | ---- |
| vw | ビューポートの幅を100分割したうちのどれだけの割合か |
| vh | ビューポートの高さを100分割したうちのどれだけの割合か |
| vmin | ビューポートの幅と高さのうち、小さい方を100分割したうちのどれだけの割合か |
| vmax | ビューポートの幅と高さのうち、大きい方を100分割したうちのどれだけの割合か |

## ビューポート

画面の幅や高さの大きさ。％との違いは親要素に影響されないこと。

# outline

要素の周囲に枠線を表示する。borderとの違いは以下。

- 上下左右の概念はない。要素が丸ければoutlineも丸くなる。
- 領域を作らない。出したり消したりしてもレイアウトを崩さない。
- borderの外側に表示される。

# width: auto;とwidth: 100%;の違い

autoは自身のborderおよびpaddingを考慮した上で、親要素の幅いっぱいの長さになる。  
100%は自身のborderおよびpaddingを考慮せずに、コンテンツ部分が親要素の幅いっぱいの長さになる。  
autoの方が直感的な理解に近い動きをする。

# メディアクエリ

CSSを適用するか否かの条件を設定できる。

## 設定方法

linkタグに設定する方法

```html
<link rel="stylesheet" href="style.css" media="screen and (max-width:480px)">
```

CSSに設定する方法

```css
@media screen and (min-width:480px) { 
  p { 
    color: #ededed;
  }
}
```

## 媒体

色々あるが、とりあえずscreenとprintだけ覚えていればよし。

## モバイルファースト

モバイルで開いたときにデスクトップでしか使用していない画像などを読み込ませないようにするため、まずはモバイルを想定してCSSを実装し、その後メディアクエリでデスクトップを指定しモバイルの設定をオーバーライドするように実装する。

# transform

transformすると現在の位置からずらしたり、回転させたり、拡大縮小、ゆがめるなどの効果を与えることができる。

## 位置や長さをJavascriptで取得する場合

getBoundingClientRect()で取得すると、効果を与えた後の位置や長さが取得される。

# tips

## 三角形を作る

```html
<span class="hoge">
  aaa
</span>
```
```css
.hoge:after {
  content: '';
  border-width: 30px 10px 0 0;
  border-color: transparent #000 transparent transparent;
  border-style: solid;
  position: absolute;
  right: 0;
  bottom: 0;
}
```
borderの境目（上記例の場合はtopとrightの境目）は斜めになる。それを利用して三角形の斜辺とする。


# アニメーション

| site | url |
| ---- | ---- |
| イージング・バウンスの確認 | https://cubic-bezier.com/ |


# 罠

## 子要素のmarginが親要素からはみ出る

親要素にborder, margin, padding, overflow:hiddenのいずれかが指定されていなければそうなる。


# IE11

## flex

### max-width:100%の画像がはみ出す

```html
<div class="outer">
  <div class="inner">
    <img src="https://via.placeholder.com/1000x500" />
  </div>
</div>
```
```css
.outer {
  width: 300px;
  display: flex;
  border: 1px solid #aa0000;
}

.inner {
  border: 1px solid #aa0000;
}

img {
  max-width: 100%;
  display: block;
}
```

flex下ではimgが親要素の幅を認識しないようだ。imgにwidth: 100%;を追加すれば解決する。