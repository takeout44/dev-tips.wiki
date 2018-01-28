Pythonのライブラリ群を使ったバックエンドのお試しで、フロントエンドはただ流行の取り入れ(2017/11)

## インストール

### 事前準備
* Homebrew: インストール済みだったのでスキップ
* iTerm2: 同上
* Google Chrome: 同上
* Git: brew install gitでインストール
* Ruby: ついでにアップデートしようとbrew install rubyして/usr/binにリンク貼ろうとしたら"Operation not permitted"が出て以下が必要だった
* System Integrity Protection無効化: https://qiita.com/mym/items/90bf9f0a6417bd785bb0
* OpenSSL: pipで使うのでbrew install opensssl -> なぜか/usr/local/opt/openssl出来なかったので自前でリンク作成。brew link opensslは出来ないので後述

### Python
これ、かなりハマりました。  
MacOS新しい、HomeBrewからOpenSSLへのリンクが張れない、PyEnvいらない、という条件のインストール手順は結局見つからなかった。。
* python: python -V（大文字） すると標準の2系がいますね
* pip: sudo easy_install pipでインストール。2系は使う気ないけど入れてしまったから放置。
* python3: CFLAGS="-I$(brew --prefix openssl)/include" LDFLAGS="-L$(brew --prefix openssl)/lib" brew install python3でインストール。このCFLAGSとLDFLAGSの設定がHomebrewでリンク張れない対策。PyEnv特にいらないし、お勉強兼ねてなのでAnacondaもなしで直接。
* pip3: pip3 install --upgrade pip setuptools wheelでアップデート。python3のインストールログに叩けと書いてあるし。

### venv/virtualenvの作成
bashの場合です。
* venvのルートディレクトリ作成: 私はホーム下にPython3Envを作成
* venv作成: python3 -m venv [環境名称]
* venv起動: source [環境パス]/bin/activateで仮想環境に入る。ターミナルの頭に環境名称が出ます。
* venv停止: deactivateで抜けます

### flaskのお試し
* flaskのインストール: pip install flaskでOK
* 入門サイト見ながらpython ~.pyで起動してブラウザからlocalhostの5000ポートにアクセスすれば参照可能。大丈夫そう。

### Atomのインストール
そのうち独立させた方がいいけどとりあえず。

公式サイトよりダウンロード
* AtomメニューからInstall Shell CommandsでiTerm2から起動可能に
* HELP > Welcom Guide > Install a Package > Open Installerから適当にパッケージ追加
* japanese-menu: メニューと設定の日本語化
* goto-definition: Option+Cmd+Enterで定義に飛ぶ

## Angular+Flaskに軌道修正

### YOEMAN

どうやらYOEMANを用いて環境構築＋テンプレートページをgenerateするのが今風らしい。  

* まずは nodebrew  
https://qiita.com/masaki7555/items/331c7c50f0355a75905f  
ぼくはbashしかほぼ使ってないので、~/.bash_profileに追記してiTerm再起動  

* generator の install  
npm install -g grunt-cli bower yo generator-angular-flask  
nodeのバージョンが新しいと、どうやら一気に指定しないといけないらしい。これもかなりハマった。  

* yo の実行  
環境を作りたいディレクトリで以下を実行  
yo angular-flask  
./install.sh  
  
以上だけでいいはずが、死ぬほどエラーが出る。結局これも諦めるというしょーもない感じ。  
本質分かろうとしないと進まないけど、走り出しでここまりハマりたくない。。

### angularJS-flask

angular flask で検索している中で見つけたもの。  
どうやら angular-flask が古いのでその後継としてイマドキのバージョンで動くようにしてくれているらしい。  

* ローカルにCloneしてお試し起動  
https://github.com/lucksd356/angularJS-flask  
無事にトップページは起動したのでOK。これを編集していくことにする。  
wsgiref のインストールだけ、print関数の挙動がPython2系じゃないといけないらしく、 pip2.7 install で個別に。  

* テストDB生成とテストデータ投入
readme通りに実行すると、python3からprint分を括弧で囲う文法になったことでエラーが発生。  
print "" みたいなのを全て print("") に変更してエラーなくなった！  
