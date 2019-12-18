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

# 関数

## functions.php

サイト画面、管理画面のどちらでも最初に実行してくれる。ユーザー関数の定義やフックの登録などに使用する。関数を定義する際は、WP等の関数と名前が被らないように適当なプレフィクスを付けるのが良い。

## ビルトイン関数

| 関数名 | 説明 | 備考 | 
| ---- | ---- | ---- |
| wp_head | スタイルシートの読み込みなど、HTMLヘッダを出力する。 | |
| wp_footer | HTMLフッターを出力する。 | |
| wp_enqueue_style | ヘッダーに出力するスタイルを登録する。 | |
| get_stylesheet_uri | テーマ専用のstyle.cssのURLを取得する。 | |
| add_action | 指定した関数をアクションフックに登録する。 | |
| language_attributes | htmlタグのlang属性を出力する。 | |
| bloginfo | 引数で指定したサイトの情報を表示する。 | 'charset' |

## フック

### アクションフック

| フック名 | 説明 |
| ---- | ---- |
| wp_enqueue_scripts | このフック内でJSやCSSの読み込みを行うことが推奨される。ハンドル名を指定することで重複読み込みの回避のメリットがある。 |

# バージョン管理

WPは下記の理由で単純にバージョン管理をすることができない。

* 管理画面から様々な変更を行うことができ、それによってファイルが変更される。
* 本番だけでプラグインをインストールするとリポジトリとの同期が崩れる。
* 自動アップデートによって、知らない間にファイルが変更される。
* WPコアファイルが多すぎてバージョン管理に含めづらい。

この問題に対しては皆それぞれの方法で立ち向かっている模様。

* themeの下だけバージョン管理する。
  * theme以外はAll-In-One Migration

