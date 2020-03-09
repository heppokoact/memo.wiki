
# コマンド

## カレントディレクトリの*.jpgをresizedディレクトリに幅360pxにリサイズして出力する

```
magick mogrify -path resized -resize 360x *.jpg
```

## 上側の余白だけを削除する

```sh
convert border.gif -gravity South \
        -background white -splice 0x1  -background black -splice 0x1 \
        -trim  +repage -chop 0x1   trim_north.gif
```

[Cutting and Bordering -- IM v6 Examples](https://www.imagemagick.org/Usage/crop/#trim)

## 最後のレイヤーだけを抜きたいが、PSDのキャンバス上の位置関係は保ちたい

```sh
hoge.psd +clone ( -clone 0 -alpha transparent ) +swap -delete 0--3 -coalesce -compose src-over -composite 
```

- +cloneで最後のレイヤーを複製し、画像シーケンスの最後に追加
- -clone 0で全レイヤーを合成した画像を複製
- (...)で特定の画像のみを加工
- -alpha transparentで画像全体の透明度を完全に透明にする
- +swapで画像シーケンスの最後の2つの順番を入れ替え
- -delete 0--3で0番目から-3番目の画像を削除


# 罠

## trimのアルゴリズム

左から1列ずつ読んでいって、その列のピクセルが全部同じ色ならその列を削除する。  
上から1行ずつ読んでいって、その行のピクセルが全部同じ色ならその行を削除する。  

[ImageMagick の画像 crop - Qiita](https://qiita.com/yoya/items/62879e6e03d5a70eed09#-trim)

# Tips

- "-"を使用すれば標準入出力を使用可能。