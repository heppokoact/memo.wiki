
# コマンド

## カレントディレクトリの*.jpgをresizedディレクトリに幅360pxにリサイズして出力する

```
magick mogrify -path resized -resize 360x *.jpg
```

# Tips

- "-"を使用すれば標準入出力を使用可能。