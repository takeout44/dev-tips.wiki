# Xamarin

まっさらなMacBookから始める、はじめてのXamarin

※現在、成功していません

# インストール作業（再インストール時＠2017/11/12）

日本語情報は最新版じゃないのもあるだろうが、失敗したので信じるべきはMS公式。（ja-jpでも英語なので英語しかなさそう？）  
https://docs.microsoft.com/en-us/visualstudio/mac/installation  
https://docs.microsoft.com/ja-jp/visualstudio/mac/installation

ここに日本語で書いていきますが、あくまで2017/11時点情報です。  
MS公式を信じることをオススメします！！  
（私はモジュール依存関係らしきエラーが解消できず失敗したので）

ということでインストールしましたが、同じくR.javaのエラーが発生。
しかも今度はパッケージの更新まで失敗する。

ビルド時のエラーログを見てみると・・

    Target _CompileJava:
    /usr/bin/javac -J-Dfile.encoding=UTF8 -d obj/Debug/android/bin/classes -classpath /Library/Frameworks/Mono.framework/External/xbuild-frameworks/MonoAndroid/v7.1/mono.android.jar:obj/Debug/__library_projects__/FormsViewGroup/library_project_imports/formsviewgroup.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Animated.Vector.Drawable/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Compat/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Core.UI/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Core.Utils/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Design/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Fragment/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Media.Compat/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Transition/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Vector.Drawable/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.v4/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.v7.AppCompat/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.v7.CardView/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.v7.MediaRouter/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.v7.Palette/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.v7.RecyclerView/library_project_imports/bin/classes.jar:obj/Debug/__library_projects__/Xamarin.Android.Support.Annotations/library_project_imports/support-annotations.jar -bootclasspath /Users/takeuchiyoshitaka/Library/Developer/Xamarin/android-sdk-macosx/platforms/android-25/android.jar -encoding UTF-8 "@/var/folders/ky/nt6_g96s65gfmhy4yqt6fyvm0000gp/T/tmp2234646d.tmp" 
    obj/Debug/android/src/private/takeout44/click/R.java:8: エラー: <identifier>がありません
    package private.takeout44.click;
           ^
    obj/Debug/android/src/private/takeout44/click/R.java:8: エラー: class、interfaceまたはenumがありません
    package private.takeout44.click;
                   ^
    obj/Debug/android/src/private/takeout44/click/R.java:8: エラー: class、interfaceまたはenumがありません
    package private.takeout44.click;
                    ^
    エラー3個
    obj/Debug/android/src/private/takeout44/click/R.java(8,8): javac error :  エラー: <identifier>がありません
    obj/Debug/android/src/private/takeout44/click/R.java(8,8): javac error : package private.takeout44.click;
    obj/Debug/android/src/private/takeout44/click/R.java(8,8): javac error : 
    obj/Debug/android/src/private/takeout44/click/R.java(8,16): javac error :  エラー: class、interfaceまたはenumがありません
    obj/Debug/android/src/private/takeout44/click/R.java(8,16): javac error : package private.takeout44.click;
    obj/Debug/android/src/private/takeout44/click/R.java(8,16): javac error : 
    obj/Debug/android/src/private/takeout44/click/R.java(8,17): javac error :  エラー: class、interfaceまたはenumがありません
    obj/Debug/android/src/private/takeout44/click/R.java(8,17): javac error : package private.takeout44.click;
    obj/Debug/android/src/private/takeout44/click/R.java(8,17): javac error : エラー3個
    obj/Debug/android/src/private/takeout44/click/R.java(8,17): javac error : 
    Done building target "_CompileJava" in project "Click.Droid.csproj" -- FAILED.

衝撃のエラー内容です。あっている気がするけど、javaお勉強しないとかなあ。

このpackage文をコメントアウトしたらリビルドは成功。Droid Simulatorが起動した。
うーん、逆になぜなくても通るのだ・・

そしてビルドし直すと当然ながら上記のpackage文が復活してビルドエラー。

# インストール作業（失敗談）

AppStoreからxcodeをインストールし、XamarinのページからXamarin Studioをインストールする。  
（検索上位にいた適当な日本語ページを見ながら）

# helloxamarinプロジェクトの実行

Xamarin.formsの新規プロジェクトを作成する。

## ビルド成功までの試行錯誤

### iOS simulator

iOS simulatorを起動しようとすると、初回ビルド時は以下のエラーが発生。

    There was problem parsing the XML in this document
    System.NotSupportedException: Could not parse xml ---> System.Reflection.TargetInovactionException: ....

xcodeを一度起動するとコンポーネントのインストールが走るので再度simulator起動・・  
無事にiOS simulatorが起動した！simulatorを停止するときはiOSをシャットダウンする。

### Droid simulator

Android simulatorを起動しようとすると、初回ビルド時にR.javaに関する3つのerrorが発生した。

    <identifier> not found ...

ソリューションエクスプローラからhelloxamarin.Droidプロジェクトのパッケージ更新をしたところ、エラーが変化。

    Found conflicts between different versions of the same dependent assembly that could not be resolved. ...(MSB3277)
    1: error: Error retrieving parent for item: ....(APT0000) in styles.xml
    ..... many APT0000 errors in styles.xml

Cacheが悪さをしてこのエラーが発生するという情報があったため ./.local/shared/Xamarin フォルダを  
zips を除いて削除したが、変化なし。

必要な Android SDK がインストールされていない場合にこのエラーが発生するという情報があったため、  
ユーザ設定のSDKからAndroid SDK Platform(Android 4.1以降)、Android SDK Build tool(23.0.1以降)を  
インストールするも変化なし。

Androidのみのプロジェクトを作成してビルドするとなぜか直ったという情報があったため、  
新規のAndroidプロジェクトを作成してシミュレータを起動するとパッケージ更新が始まった。  
ref. http://tech-tokyobay.manju.tokyo/archives/563

が、このAndroidプロジェクトでもR.javaの当初のエラーが再発し、  
パッケージ更新することでvalues-v14.xmlに対するAPT0000エラーととなった。

このvalues-v14.xmlに対するエラーは、明確にAndroid SDK不足らしい。  
API14はAndroid4.0向けのバージョンなので惜しい。。  
ref. http://www.nuits.jp/entry/2016/04/07/215641

他でもAndroid SDKを一度全て削除してからインストールするといいよ、という情報もあったため  
以下をベースラインに新しいものは追加しつつ、Android SDKを一度全て削除してから再インストールした。  
ref. https://qiita.com/Nuits/items/055c36df0ef178c4769c

上記の過程で、Android SDKを全て削除した状態でVisual Studioを再起動すると、  
MonoFrameworkの最新版を入れろというエラーが発生。インストール実施。

XamarinのSDKマネージャから再インストールしようとしたところ、Android SDK がないから  
パスを選択しろと言われるが、SDKはないので選択できるものはない。。

手動でAndroid SDKをインストールしようとするも、そちらもSDK ManagerがGUIで起動できない。  
SDK Managerをコマンドラインで実行すれば動作はしそうであるが、、

もう継ぎ接ぎでひどすぎるので全て再インストールする！！
