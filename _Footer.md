# メモ
.dotfileにあるのがメインで、この内容をローカルへ反映させる。
以下のコマンドで、本レポジトリ内のファイルで、ローカルに対してシンボリックリンクを作成する。
ただし、.gitconfigファイルがすでにローカルにあると失敗するのでユーザディレクトリ直下から退避させる必要がある。
<例>
- ln -s ~/dotfiles/.gitconfig ~/.gitconfig
- ln -s ~/dotfiles/.zshrc ~/.zshrc

# メモ
./zshrc読み込み
source ~/.zshrc
