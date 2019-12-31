# 初期化

```git
git config user.name "heppokoact"
git config user.email "heppokoact@gmail.com"
```

# git操作

## URLのリモートリポジトリを追加する
```
git remote add origin URL  
```
originはこのURLのリポジトリにつけた名前である。

# ローカルでの変更を取り消す
```
git checkout <filename>  
```
resetでやろうとすると下記のようになる。resetにはコミットハッシュしか指定できない。
```
git reset HEAD Home.md --hard
fatal: Cannot do hard reset with paths.
```

# .gitignore

## 特定のファイルは無視しない
```gitignore
/hoge/*
!/hoge/dontignore.txt

# 何階層か下のディレクトリの場合は各ディレクトリに対して無視しない設定が必要
/hoge/*
!/hoge/fuga/
/hoge/fuga/*
!/hoge/fuga/dontignore.txt
```