# 導入の検討

## ReactNativeでできないこと

- 複雑なジェスチャー
- こだわりのUI/UX

### Expoではできないこと

- Expoが提供しない機能
  - 独自広告SDKの利用

## いいとこ

- コードベースのほとんどがAndroidとiOSで共有できる。
- Reactの生産性で開発できる。
- hot reloadingで生産性を向上できる。

## わるいとこ

- 初期化・初回レンダリングは遅いかも。
- エラーが発生したときのデバッグが難しい。
- オープンソースライブラリの品質が悪い。
  - AndroidとiOSの両方に精通しているエンジニアが少ない。
- アプリサイズが大きくなる。

## 導入のポイント

- Reduxは必要ない。必要になるほど複雑なアプリはむしろReactNativeには向いていないかも。

# コンポーネント

## DatePciker

DatePcikerはAndroidとiOSでコンポーネントが違う。その辺をラップしたサードパーティのコンポーネントもある。  
公式のコンポーネントはピッカーがダイレクトに埋め込まれるが、サードパーティのコンポーネントはモーダルになる。モーダルのほうが使い勝手は良さげ。

[クロスプラットフォーム対応のDateTimePicker - Qiita](https://qiita.com/kkenya/items/12e77fa2c3cf9a258479)

# 注意事項

## Imageコンポーネントの表示

Imageコンポーネントはスタイルでサイズを指定しないと表示することができない。実際の運用ではDimensionsなどのAPIを利用して画面幅を取得し、画像を表示する。

## Buttonコンポーネントのスタイル

Buttonコンポーネントには原則スタイルを設定できない。スタイルを設定したい場合はButtonの代わりにTouchableOpacityを使用し、子要素にImage等任意の見た目になるものを指定すること。

## widthのautoと100%の違い

autoはコンテンツの幅になる。100%は親要素の幅になる。

## TextにborderBottomColorが当たらない

バグ？Viewで囲ってそっちに指定すればOK。  
なお、borderBottomWidthの方は当たる。borderColorなら当たるが、これはborderWidth専用っぽい。

## WebViewのスタイル

WebViewにはwidth, heightが効かない。Viewで囲ってそっちに指定すれば良い。

# 問題

## pod install中にInstalling glog (0.3.5)でこける

[pod install fails due to glog · Issue #25561 · facebook/react-native](https://github.com/facebook/react-native/issues/25561)

## Objects are not valid as a React child

```js
// 誤
<TextInput onChange={...}>
// 正
<TextInput onChangeText={...}>
```

## destroy is not a function

下記のようにすると発生する。

```js
useEffect(async () => {
    // 何らかの処理
}, []);
```

useEffectに与えている関数はアンマウント時のクリーンアップ処理に使う関数を戻すべき（または戻り値なしにすべき）であるが、asyncすると実際にはPromiseが戻り値になるため、エラーが発生する。対処法は下記の通り。

```js
async function someFunction() {
    // 何らかの処理
}
useEffect(() => {
    someFunction();
}, []);
```

ついうっかり下記のようにすると戻り値がPromiseになるので注意すること。

```js
useEffect(() => someFunction(), []);
```

[TypeError: func.apply is not a function / Uncaught TypeError: destroy is not a function · Issue #14838 · facebook/react](https://github.com/facebook/react/issues/14838)

# 参考サイト

[react-native初学者が学習を始める前に知っておくべき6のtips - Qiita](https://qiita.com/kaba/items/03053d3b9ab356e00557)  
[React Native 一問一答 - Qiita](https://qiita.com/gonta616/items/59ca174ca5068a805a18)
[React Native開発を1年ぐらいやって得たことのまとめ（プロジェクトの始め方・追加でやっておいたほうが良いこと） - Qiita](https://qiita.com/mk2/items/39586beea71920a07af4)

# 参考書籍

[Amazon.co.jp： React NativeとExpoで作るiOS・Androidアプリ開発入門 - これ一冊でストアリリースまで進める本格的入門書 - 1/3 eBook: ナカノヒトシ: Kindleストア](https://www.amazon.co.jp/React-Native%E3%81%A8Expo%E3%81%A7%E4%BD%9C%E3%82%8BiOS%E3%83%BBAndroid%E3%82%A2%E3%83%97%E3%83%AA%E9%96%8B%E7%99%BA%E5%85%A5%E9%96%80-%E3%81%93%E3%82%8C%E4%B8%80%E5%86%8A%E3%81%A7%E3%82%B9%E3%83%88%E3%82%A2%E3%83%AA%E3%83%AA%E3%83%BC%E3%82%B9%E3%81%BE%E3%81%A7%E9%80%B2%E3%82%81%E3%82%8B%E6%9C%AC%E6%A0%BC%E7%9A%84%E5%85%A5%E9%96%80%E6%9B%B8-1-3-ebook/dp/B07L95K78R/ref=pd_aw_sbs_351_1/357-8502241-8640545?_encoding=UTF8&pd_rd_i=B07L95K78R&pd_rd_r=81e59200-e5af-429a-bef6-9a247163d107&pd_rd_w=icpZn&pd_rd_wg=uIpR0&pf_rd_p=aeee4cf9-9af8-43b4-b05c-0ae7c82d9d5e&pf_rd_r=413QV2HAAB04AQRKZP0Q&psc=1&refRID=413QV2HAAB04AQRKZP0Q)  
[#1人チーム本 ノウハウなしでも1人でなんとかなる React Native - BOOTH](https://booth.pm/ja/items/1315573)  