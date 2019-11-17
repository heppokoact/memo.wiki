# Tips
## 特定コンテナのみビルド

```
docker-compose build <コンテナ名>
```

## 特定コンテナのみ再読み込み

```
docker-compose up -d --no-depth --force-recreate <コンテナ名>
```

* --no-depth  
リンクしているコンテナは対象外。

* --force-recrete  
イメージから再起動する。これをつけないとサスペンドしたコンテナを再起動。