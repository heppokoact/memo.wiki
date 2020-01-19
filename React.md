[[React開発環境_20191013]]  
[[React感想]]

# hooks

## hooksのメリット

- ステートフルなロジックをコンポーネント間で再利用できる。
  - ステートをコンポーネントが保持するやり方では、ステートフルなロジックをコンポーネント間で再利用するのは難しい。
  - ステートをstore的なところに切り出すことによってステートフルなロジックを関数に切り出すことができるようになり、カスタムフックとして再利用できるようになった。
- 関連する処理を同じ関数内にまとめられるようになったため、理解しやすくなった。
  - 例えば下記の処理。
    - componentDidMount
    - componentDidUpdate
    - componentWillUnmount
- クラスより関数のほうが人間にとってわかりやすい。
  - thisの問題がない。
- クラスより関数のほうが機械にとってわかりやすい。
  - minifyの効率が良い。
  - ホットリローディングが失敗しにくい。

## ifやforの中ではHooks APIは呼べない？

呼び出す順序が保たれる必要があるため、ifやforの中では呼べないとのことだが、（おそらく）これはコンポーネント内での話。Reactの公式には「フックを呼び出すのはトップレベルのみ」と書いてある。（おそらく）hooksのコンテキストはコンポーネントごとに管理されていて、ifやforの中であったとしても別コンポーネントになっていればHooks APIが使える。

## 値の共有
異なるコンポーネント間でuseStateしている値を共有したい場合はどうする？

- 親コンポーネントがuseStateしてpropsで渡す。
- contextで渡す。
- Reduxなどのstoreを導入する。

### 参考

[State Management with React Hooks — No Redux or Context API](https://medium.com/javascript-in-plain-english/state-management-with-react-hooks-no-redux-or-context-api-8b3035ceecf8)
[State management using only React Hooks - LogRocket Blog](https://blog.logrocket.com/state-management-using-only-react-hooks/)
[philippguertler/react-hook-shared-state: A simple way to create shared state using the hook API from React.](https://github.com/philippguertler/react-hook-shared-state)

## 副作用の実行
useEffectに指定した関数はrenderのたびに実行されるし、なんならクリーンアップ関数も毎回実行される。  
→第2引数に指定した値が変化しなければ副作用及びクリーンアップは実行されない。空配列を渡せば各1度だけ実行されるようにできる。