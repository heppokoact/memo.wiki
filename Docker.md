# Tips
## 特定コンテナのみビルド

```
docker-compose build <コンテナ名>
```

## 特定コンテナのみ再読み込み

```
docker-compose up -d --no-deps --force-recreate <コンテナ名>
```

* --no-deps  
依存コンテナは対象外。

* --force-recrete  
イメージから再起動する。これをつけないとサスペンドしたコンテナを再起動。