AdpressoSample_unity
=======

require
----

- Unity 5.Xを対象としています。
- 検証はUnityバージョン5.4にて行いました。
- Androidバージョン4.0.3以上
- iOSバージョン7.0以上


Unity用サンプル
----

- adpresso_unity_sample ディレクトリはサンプル実装です。
- adpresso.unitypackage はUnityパッケージです。


サンプルの実行
------

- Unityプロジェクトとしてadpresso_unity_sampleを開いてください
![open_adpresso_unity_sample](wiki/images/open_sample.png)

- Main Cameraを選択し、インスペクターの各Publisher Idを管理画面のPublisher ID より入力してください。
![PublisherId_edit](wiki/images/PublisherId_edit.png)

- iOSもしくはAndroidでビルド、実行するにはメニューの「File」-> 「Build Settings」よりよりプラットフォームを選択してBuild And Runを実行してください。
![Build_setting](wiki/images/Build_setting.png)

- Unityで作られたXcodeプロジェクトを実行しようとすると
 CodeSiginでエラーになる場合がありますので、その時はご自身のプロファイルをご指定ください。
![code_signing_err](wiki/images/code_signing_err.png)


導入手順
------

- adpresso.unitypackageをインポートしてください。
  - Assets -> Import Package -> Custom Packageからadpresso.unitypackageをインポートします。
![PackageImport](wiki/images/import_unity_package.png)
- 広告を表示する方法
  - バナー広告を表示する
    - `Assets/Plugins/Adlantis/Adview.cs` スクリプトをシーン内のオブジェクトの１つにドラッグしてください。
    - 下記のようにバインドされたオブジェクトを選択してインスペクターパネルでバナー広告用のPublisherIdと広告表示する場所を設定してください。
![banner_setting](wiki/images/banner_setting.png)
  - インタースティシャル広告を表示する
    - `Assets/Plugins/Adlantis/AdlantisInterstitial.cs` スクリプトをシーン中のオブジェクトの一つにドラッグしてください。
    - 下記のように、バインドされたオブジェクトを選択して、インスペクターパネルでインタースティシャル広告用のpublisher IDを設定してください。
![interstisial_setting](wiki/images/interstisial_setting.png)
  - アイコン広告を表示する (Androidのみ)
    - `Assets/Plugins/Adlantis/AdlantisInterstitial.cs`  スクリプトをシーン中のオブジェクトの一つにドラッグしてください。
    - 広告表示するを設定には, まず`Icons`のを展開してください、続いてSizeに表示したいアイコン広告数を設定した上でそれぞれの座標を設定してください。アイコンの下にテキストを表示したい場合、showTextをチェックしてください。テキストの色はTextColorで設定してください。
    ![icon_setting](wiki/images/icon_setting.png)

- iOSにエクスポートする方法
  - メニューのFile -> Build Settings... よりBuild Settingsパネルを開き、Player Settings... でインスペクターパネルを開いてください。
  - Target minimum iOS Versionを7.0以上に設定してください。
![Player Settings](wiki/images/player_setting.png)
  - Xcode7以上をお使いの場合、「Build Settings」→「Build Options」→「Enable Bitcode」をNoに設定してください。
    　これは現状のUnityがBitcodeをサポートしていないためです。将来的にUnityがサポートをした場合はAdlantisのSDKは対応済みですのでこの設定をYesにしてください。

- Androidにエクスポートする場合
  - Google Play Serviceをインポートします。
    - `$SDK_ROOT/extras/google/m2repository/com/google/android/gms/play-services-gcm/{VERSION}/play-services-gcm-{VERSION}.aar` ファイルを `Assets/Plugins/Android` にコピーします。
    - `Assets/Plugins/Android/AndroidManifest.xml` の`google_play_services_version`のvalueをインポートしたバージョンに書き換えてください。
    - アプリケーションをデバイスで実行してください。
