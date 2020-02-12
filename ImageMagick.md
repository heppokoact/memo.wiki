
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

# 罠

## trimのアルゴリズム

左から1列ずつ読んでいって、その列のピクセルが全部同じ色ならその列を削除する。  
上から1行ずつ読んでいって、その行のピクセルが全部同じ色ならその行を削除する。  

[ImageMagick の画像 crop - Qiita](https://qiita.com/yoya/items/62879e6e03d5a70eed09#-trim)

# Tips

- "-"を使用すれば標準入出力を使用可能。