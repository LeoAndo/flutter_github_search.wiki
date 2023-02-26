# STEP1: fine-grained personal access tokenの作成
[手順](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#fine-grained-personal-access-token-%E3%81%AE%E4%BD%9C%E6%88%90)に沿ってaccess tokenを作成してください。


# STEP2: fvmのインストール
Flutter SDKのバージョン管理にfvmを利用しています。<br>
[手順](https://fvm.app/docs/getting_started/installation)に沿ってインストールしてください。<br>

# STEP3: プロジェクトをクローンしVscodeで開きます。<br>

flutter_github_search　をVscodeで開く。<br>
```
git clone https://github.com/LeoAndo/flutter_github_search.git
cd flutter_github_search
```

次に、Vscode上のターミナルで以下のコマンドを実行します。<br>
https://github.com/LeoAndo/flutter_github_search/blob/develop/.fvm/fvm_config.json#L2 に記載のバージョンを指定してください。<br>
```
fvm use 3.7.3
```

コマンド実行が完了したらVS codeを再起動してください。

# STEP4: Vscodeの拡張機能のインストール
Vscodeの拡張機能でチーム内で統一させたいものは[extensions.json](https://github.com/LeoAndo/flutter_github_search/blob/develop/.vscode/extensions.json)に定義しています。<br>
`extensions.json`に指定した拡張機能を以下の手順に沿ってインストールします。すでにインストール済みの人はスキップしいてください<br>

<img width="520" alt="スクリーンショット 2023-02-15 15 18 20" src="https://user-images.githubusercontent.com/16476224/218948182-60d66445-dece-4f4d-9dab-b014305af058.png">

1: 拡張機能ボタンをクリック<br>
2: 入力欄に「@recommended」と入力する<br>
3: 結果表示された拡張機能を全てインストールする (`extensions.json`の設定値により、ここの表示内容は変わります。)<br>


# STEP5: アクセストークンの設定

STEP1で作成した「fine-grained personal access token」をdart_defineは以下のjsonの環境変数に設定してください。<br>
https://github.com/LeoAndo/flutter_github_search/blob/develop/dart_define/development.json#L5<br>
https://github.com/LeoAndo/flutter_github_search/blob/develop/dart_define/production.json#L5<br>
https://github.com/LeoAndo/flutter_github_search/blob/develop/dart_define/staging.json#L5<br>

# STEP6: アプリのデバック実行
アプリ実行時のパラメータ設定をチーム内で統一させたいものは[launch.json](https://github.com/LeoAndo/flutter_github_search/blob/develop/.vscode/launch.json)に定義しています。<br>
また、[Dart-define-from-file](https://github.com/LeoAndo/flutter_github_search/tree/develop/dart_define)を使ってビルドタイプごとの環境変数を切り替えています。<br>
以下の通り、アプリのデバック実行を行ってください。<br>

<img width="481" alt="スクリーンショット 2023-02-15 15 23 20" src="https://user-images.githubusercontent.com/16476224/218949044-a891f502-9f01-4728-8eaa-7ecd704f1af2.png">

<img width="423" alt="スクリーンショット 2023-02-15 15 23 59" src="https://user-images.githubusercontent.com/16476224/218949149-05f35c18-0a59-4a83-bb69-d526731d2774.png">

**STEP7以降は、ローカル環境でリリースビルドを行いたい場合に必要です。<br>**

## STEP7: リリース用の署名ファイルの作成
[手順](https://developer.android.com/studio/publish/app-signing?hl=ja#generate-key)　を参考に作成してください。<br>
作成した署名ファイルをrelease.keystoreにrenameし、「プロジェクト/android/」直下に配置してください。<br>

## STEP8: リリース用の署名ファイルのパスワード設定

### android/直下に`key.properties`を作成し以下の通り設定値追加してください。

<img width="563" alt="スクリーンショット 2023-02-26 12 43 35" src="https://user-images.githubusercontent.com/16476224/221391141-83439384-c50f-456e-8b90-c3d74b37965c.png">

### MakeFileを使ってリリースビルドします

https://github.com/LeoAndo/flutter_github_search/blob/develop/Makefile#L44:L46
```
make build-android-prod
```
