Pythonのライブラリ群を使ったバックエンドのお試しで、フロントエンドはただ流行の取り入れ(2017/11/23)

## インストール

### 事前準備
* Homebrew: インストール済みだったのでスキップ
* iTerm2: 同上
* Google Chrome: 同上
* Git: brew install gitでインストール
* Ruby: ついでにアップデートしようとbrew install rubyして/usr/binにリンク貼ろうとしたら"Operation not permitted"が出て以下が必要だった
* System Integrity Protection無効化: https://qiita.com/mym/items/90bf9f0a6417bd785bb0

### Atomのインストール
そのうち独立させた方がいいけどとりあえず。

公式サイトよりダウンロード
* AtomメニューからInstall Shell CommandsでiTerm2から起動可能に
* HELP > Welcom Guide > Install a Package > Open Installerから適当にパッケージ追加
* japanese-menu: メニューと設定の日本語化
* goto-definition: Option+Cmd+Enterで定義に飛ぶ

### iTerm
