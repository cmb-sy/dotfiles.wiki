# メモ
.dotfileにあるのがメインで、この内容をローカルへ反映させる。
以下のコマンドで、本レポジトリ内のファイルで、ローカルに対してシンボリックリンクを作成する。
ただし、.gitconfigファイルがすでにローカルにあると失敗するのでユーザディレクトリ直下から退避させる必要がある。
<例>
- ln -s ~/dotfiles/.gitconfig ~/.gitconfig
- ln -s ~/dotfiles/.zshrc ~/.zshrc
- ln -s settings.json ~/Library/Application\ Support/Code/User/settings.json

シンボリックリンク削除
unlink ~/Library/Application\ Support/Code/User/settings.json

# メモ
./zshrc読み込み
source ~/.zshrc


環境変数はzshenv
インストールしたものを自動でパスを通す（brewでインストールしたもの）
consoleを改造→いまいるディレクトリが自動で流れる。
starshipをいれる。
zshrcのプラグインで有効かどうか

fzfが検索する仕組みで。fzfと組み合わせると面白いことができる。

