# Xamarin

新品のまっさらなMacBookから始める、はじめてのXamarin

# インストール作業

AppStoreからxcodeをインストールし、XamarinのページからXamarin Studioをインストールする。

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

Cacheが悪さをしてこのエラーが発生するという情報があったため ./.local/shared/Xamarin フォルダを zips を除いて削除したが、変化なし。

必要な Android SDK がインストールされていない場合にこのエラーが発生するという情報があったため、ユーザ設定のSDKから
Android SDK Platform(Android 4.1以降)、Android SDK Build tool(23.0.1以降)をインストールするも変化なし。

Androidのみのプロジェクトを作成してビルドするとなぜか直ったという情報があったため、
新規のAndroidプロジェクトを作成してシミュレータを起動するとパッケージ更新が始まった。
ref. http://tech-tokyobay.manju.tokyo/archives/563

が、このAndroidプロジェクトでもR.javaの当初のエラーが再発した。
