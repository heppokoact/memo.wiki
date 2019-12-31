# URLのリモートリポジトリを追加する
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