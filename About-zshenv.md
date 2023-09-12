#### export PATH="/usr/local/bin:${PATH}": 
/usr/local/bin が PATH の先頭に追加され、新しいコマンドが他の場所のコマンドよりも優先されるようになる。システム全体でカスタムのコマンドやアプリケーションを管理する場合に非常に便利。

#### export PATH="${HOME}/.asdf/bin:${HOME}/.asdf/shims:${PATH}"
$HOME/.asdf/bin と $HOME/.asdf/shims ディレクトリを PATH の先頭に追加する。asdfを使用して異なるバージョンのコマンドを管理する場合に役立つ。
