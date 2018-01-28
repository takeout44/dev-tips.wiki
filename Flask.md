PythonのWebフレームワークであるFlaskを触っていて出てきたTipsを書きます

## 目次テスト
- [test](###Cache-Controlを指定してブラウザのキャッシュを無効にする方法)

a  
a  
a  
a  
a  

## 各種Tips

a  
a  
a  
a  
a  

### Cache-Controlを指定してブラウザのキャッシュを無効にする方法

サーバ側でコントロールするために、普通はhtmlファイルのheader内、metaタグに以下のような感じで指定すると思います。  

    <meta http-equiv="Pragma" content="no-cache">
    <meta http-equiv="Cache-Control" content="no-cache">
    <meta http-equiv="Expires" content="-1">

Jinja2を採用しているFlaskだと、直感的にはtemplateファイルのheaderに記載するのかな？と思いきや、  
それだと実際に飛んでいるレスポンスを見るとCache-Control=publicとかなって効かないです！  

以下のStackOverFlowの記事を参考にするとうまくいきます。  
> Disabling caching in Flask  
> https://stackoverflow.com/questions/34066804/disabling-caching-in-flask

ぼくはこんな感じに実装。  

    @app.after_request
    def add_header(r):
        # Add headers to both force latest IE rendering engine or Chrome Frame,
        # and also to cache the rendered page for 10 minutes.
        r.headers["Cache-Control"] = "no-store"
        r.headers["Pragma"] = "no-cache"
        r.headers["Expires"] = "0"
        return r
