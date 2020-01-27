# ショートカット

## フォーカス移動

| 操作 | 効果 |
| ---- | ---- |
| Cmd + 0 | サイドバーにフォーカス移動、もう一度押すとエディタに戻る |
| Cmd + 1 | １番目のエディタにフォーカス移動、２なら２番目、３なら３番目に移動 |
| Cmd + E | エクスプローラーにフォーカス移動 | 
| Cmd + G | Source Controlにフォーカス移動 |

## 表示/非表示

| 操作 | 効果 |
| ---- | ---- |
| Ctrl + @ | terminal表示。Shift付きで非表示 |


# 問題

## htmlの変なところで改行が入る

```html
<label for="inputEmail3" class="col-sm-2 col-form-label"
  >イベント名</label
>
```

インライン要素は表示に関わることがあるため、上記のようにフォーマットされる。  
HTML Whitespace Sensitivityをignoreに変更すればこの挙動を抑止できる。

https://takeda-san.hatenablog.com/entry/2019/09/08/231123

## VisualModeで行選択（Ctrl + V）するとエラーが発生する

```
ModeHandler: unexpected selection mode. selectionMode=4
```

Mirror Cursor On Matching Tagをfalseに設定すればエラーを解決できる。