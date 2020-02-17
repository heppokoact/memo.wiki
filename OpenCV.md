
# インストール

失敗しやすくて難しい。Mac Catalinaでは下記の通り。

```sh
brew install cmake opencv
brew link --force opencv
export OPENCV4NODEJS_DISABLE_AUTOBUILD=1
npm i opencv4nodejs
```

[macOS+Node.js +OpenCV環境の構築 - Qiita](https://qiita.com/hnw/items/3d390bfb64c1bde420e6)