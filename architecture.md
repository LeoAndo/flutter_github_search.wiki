アプリのアーキテクチャは以下のガイドラインを意識しています。<br>
https://developer.android.com/topic/architecture<br>

<img width="536" alt="スクリーンショット 2023-02-15 14 28 44" src="https://user-images.githubusercontent.com/16476224/218940816-4c492ccf-ea86-4afb-b284-2c8917a3cea6.png">

UI Layerは[lib/ui](https://github.com/LeoAndo/flutter_github_search/tree/develop/lib/ui) 、 Domain Layerは[lib/domain](https://github.com/LeoAndo/flutter_github_search/tree/develop/lib/domain) 、 Data Layerは[lib/data](https://github.com/LeoAndo/flutter_github_search/tree/develop/lib/data)に配置しています<br>

<img width="538" alt="スクリーンショット 2023-02-15 14 39 19" src="https://user-images.githubusercontent.com/16476224/218942319-2e769057-c501-4dd0-9243-8e45976fe76d.png">

上記のState holdersは[StateNotifier](https://github.com/LeoAndo/flutter_github_search/blob/develop/lib/ui/detail/detail_state_notifier.dart)を使う運用にしています。<br>
UI elementsは、[Widget](https://github.com/LeoAndo/flutter_github_search/blob/develop/lib/ui/detail/detail_screen.dart)になります。<br>

## 実装メモ
- 各環境への切り替えは`dart-define-from-file`を使って制御します [PR](https://github.com/LeoAndo/flutter_github_search/pull/32)
- API KEYなどの秘匿情報は、[Dart-define-from-file](https://github.com/LeoAndo/flutter_github_search/blob/develop/.vscode/launch.json) + [環境変数ファイル](https://github.com/LeoAndo/flutter_github_search/blob/develop/dart_define/development.json#L5)で管理する運用にしています。
  - チームメンバーはローカル環境にてここの値を書き換えます。 **より良い形を模索中....**
- ui layer
  - シンプルなロジックであれば`StateNotifier`で直接Repositoryを呼び出します。
  - エラーハンドリング(try catch)は`StateNotifier`で行います。
  - [Threading](https://developer.android.com/jetpack/guide/ui-layer#threading-concurrency)
  - StateNotifierはStateHolderに該当します。シンプルな画面であれば、StateNotifierなしで、[setState](https://api.flutter.dev/flutter/widgets/State/setState.html)を使う手もありかもしれない。
  - riverpodは[flutter_riverpod](https://pub.dev/packages/flutter_riverpod/versions)を使う運用です
  - [hooks_riverpod](https://pub.dev/packages/hooks_riverpod)はチームメンバ全員が完全に理解した上で適切に使わないと思わぬ副作用を招くと判断し導入していません
    - 細かい理由としては以下の画像の通り、Jetpack Composeの`LaunchedEffect`の扱いの注意点と同じで`hooks_riverpod`は副作用を招きやすいパッケージのため最終手段として取っておきたい。[link](https://developer.android.com/jetpack/compose/side-effects#rememberupdatedstate)<br>
<img width="876" alt="スクリーンショット 2023-02-15 14 52 41" src="https://user-images.githubusercontent.com/16476224/218944247-75c8e7e7-07c6-488c-87e7-f72f354bed17.png">

- domain layer
  - Pure Dartのコードで実装する意識(努力目標としたい)
    - FlutterSDK(packageが'flutter/*'で始まるもの)に依存しない運用にしたいが現状のFlutterアプリ開発では3rdライブラリに頼ることは必須といって良い。
  - [Threading](https://developer.android.com/jetpack/guide/domain-layer#threading)
  - Model(kotlinでいう data class)はこのレイヤで持つ.[freezed](https://pub.dev/packages/freezed/versions)を使う。
  - StateNotifierで同じロジックを作成したり、複数のRepositoryを呼び出してStateNotifierの処理が肥大化する場合はXXXUseCaseクラスを作成し処理を切り分ける運用にする。
    - https://www.youtube.com/watch?v=gIhjCh3U88I

- data layer
  - 小規模アプリでは、`domain entity` と `mapper`は不要かもしれない。`data entity`を直接UIレイヤーで使う。
    - https://www.youtube.com/watch?t=79&v=cfak1jDKM_4&feature=youtu.be
  - 異常系は、シールドクラスで作成したカスタムExceptionをthrowさせる。シールドにしておくとUIレイヤー側でチェック漏れを防げる。
    - 現状、シールドの実装は[freezed](https://pub.dev/packages/freezed/versions)に頼っている。
  - [Threading](https://developer.android.com/jetpack/guide/data-layer#threading)

- Proguard / R8 (For Android)
  - Stableのライブラリを使わないと、本番リリース時に思わぬトラブルを招くので、alpha版のライブラリは極力使わない。
  - Native Androidアプリの開発にて、Navigationライブラリのalpha版利用時に痛い思いをした。https://github.com/LeoAndo/AndroidAppTemplate/issues/40#issue-925121453


# 利用パッケージ
パッケージの利用は最小限にしたい<br>
https://pub.dev/packages/cached_network_image/versions<br>
https://pub.dev/packages/logger/versions<br>
https://pub.dev/packages/freezed/versions<br>
https://pub.dev/packages/http/versions<br>
https://pub.dev/packages/import_sorter/versions<br>
https://pub.dev/packages/dynamic_color<br>
https://pub.dev/packages/flutter_riverpod/versions<br>
https://pub.dev/packages/package_info_plus/versions<br>