## 概要
zshのプラグインマネージャで、自分好み設定の.zshrc に記述するのに最適。
様々なプラグインをインストールできるが、入れるすぎるのはよくないのでほどほどに。
## 採用理由
他のzshプラグインのOh My Zshより軽いため。
##使い方
公式に沿って行う方法を書くが、本レポジトリで全て完結するようにコードは書いてある。
[zplug](https://github.com/zplug/zplug)
#### 1. zshプラグインをクローンする。
curl -sL --proto-redir -all,https https://raw.githubusercontent.com/zplug/installer/master/installer.zsh| zsh
.zplugがホームディレクトリにできるが、これは「zplug hoge」のようにzplugでプラグインを読みこむもの。プラグインを書き込むところではない。

#### 2. .zplugの初期化するファイルを作成する。
.zplugs（任意の名前）を作成し.zshrcから読み込むようにする。この.zplugsには「source ~/.zplug/init.zsh」を書く。これは、zplugの初期化を行うファイルであり、zplugを有効にし、プラグインを読み込めるようになる。

#### 3. プラグインを書き込む
.zplugsに必要なプラグインを書き込む。zshrcで読み込むので、初期化するコマンドの後に書いていく。