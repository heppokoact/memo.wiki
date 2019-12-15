# セットアップ

## プラグイン

| 名前 | 説明 |
| --- | --- |
| WP Multibye Patch | 【必須】マルチバイト文字のサポート |
| Akismet Anti-Spam | 【必須】スパムフィルター |
| WP Total Hacks | よくある拡張のセット |
| Simple Map | レスポンシブ対応のGoogleMap |
| Jetpack | 様々な拡張機能を一気に導入できる |
| Contact Form 7 | お問い合わせフォーム |
| Advanced Automatic Update | メジャーアップデートやプラグインのアップデートも自動化できる |
| SiteGuard WP Plugin | ログイン周りのセキュリティ強化 |
| WP Mail SMTP | SMTPの設定を行う |


## メール

デフォルトではWPはlocalhostのSMTPサーバーを使用しようとする。SMTPサーバーが他にある場合はWP Mail SMTPプラグインで設定する。

## デバッグ

```php
// wp-config.php
define('WP_DEBUG', true);
```

# バージョン管理

WPは下記の理由で単純にバージョン管理をすることができない。

* 管理画面から様々な変更を行うことができ、それによってファイルが変更される。
* 本番だけでプラグインをインストールするとリポジトリとの同期が崩れる。
* 自動アップデートによって、知らない間にファイルが変更される。
* WPコアファイルが多すぎてバージョン管理に含めづらい。

この問題に対しては皆それぞれの方法で立ち向かっている模様。

* themeの下だけバージョン管理する。
  * theme以外はAll-In-One Migration
