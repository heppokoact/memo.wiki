# 罠
## XMLから配列への変換
```php
json_decode(json_encode(simplexml_load_string($xml)), true);
```
要素数が1個の場合、配列にならない。
```xml
<books>
  <book>リーダブルコード</book>
</books>
```
```json
{"book": "リーダブルコード"}
```

要素数が複数個の場合、配列になる。
```xml
<books>
  <book>リーダブルコード</book>
  <book>DomainDrivenDesign</book>
</books>
```
```json
{"book": ["リーダブルコード", "DomainDrivenDesign"]}
```
simplexml_load_stringだけして要素をXPathで取り出すのが幸せかもしれない。

# docker
## xdebug

```Dockerfile
# Dockerfile
RUN apt-get update && \
    pecl install xdebug
```

```ini
; php-xdebug.ini
[xdebug]
; xdebugのインストール先を指定(Dockerコンテナ内)(インストール先の日付のところは変わる可能性があるので注意)
zend_extension=/usr/local/lib/php/extensions/no-debug-non-zts-20180731/xdebug.so
xdebug.remote_enable=1
xdebug.remote_autostart=1
; デバッグで使用するポートを指定(9000は被る可能性があるので900１で)
xdebug.remote_port=9001
; Dockerコンテナ内部から見たホストを指定
xdebug.remote_host=host.docker.internal
; ログ出力先
xdebug.remote_log=/var/log/xdebug/xdebug.log
```

```docker-compose
# docker-compose
    volumes:
      - ./php/conf/php-xdebug.ini:/usr/local/etc/php/conf.d/php-xdebug.ini
      - ./php/log/xdebug:/var/log/xdebug
```

```json
// lunch.json
    {
      "name": "Listen for XDebug",
      "type": "php",
      "request": "launch",
      "port": 9001,
      "pathMappings": {
        "/var/www/html": "${workspaceFolder}/html"
      }
    },
```