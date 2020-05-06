[https://flutter.dev/docs/get-started/web](https://flutter.dev/docs/get-started/web)

すでに通常の方法でflutterプロジェクトを作っている場合

セットアップ＋デバッグ実行

```
$ flutter channel beta
$ flutter upgrade
$ flutter config --enable-web
$ flutter create .
$ flutter run -d chrome
```

ビルド

```
$ flutter build web
```

特に引数を設定しなくてもリリースビルドになるらしい。
https://flutter.dev/docs/deployment/web#building-the-app-for-release


]

### 1. mediaquery
https://qiita.com/najeira/items/c98c5fec9c71104f8263

```dart
    final windowWidth = MediaQuery.of(context).size.width;

    return 
      Padding(
          padding: windowWidth > 800
              ? EdgeInsets.symmetric(horizontal: 140)
              : EdgeInsets.symmetric(horizontal: 0),
          child: Container()
```


### 2. assets
画像のデバッグ時はキャッシュの削除を忘れないようにしましょう。これで少しハマりました。

web/assets/story/1/hokuma.jpg を表示させないとします

1. まず web/ 配下に　assets/story/1/hokuma.jpg ファイルをディレクトリと一緒に作成します
2. pubspec.yamlに以下を追記します

```dart
flutter:
  assets:
   - web/assets/
```

3. Imageウィジェットの使い方
以下のようにImage.networkを使ってアクセスできます

```dart
Image.network('assets/story/1/hokuma.jpg'),
```


### 3. パイパーリング
サンプル

![サンプル画像](https://github.com/TetsuFe/state_notifier_sample6/blob/master/docs/images/hyperlink_sample.png)

https://pub.dev/packages/url_launcher_web を使います

pubspec.yamlに以下を記述

```yaml
dependencies:
  url_launcher: ^5.1.4
  url_launcher_web: ^0.1.0
```

使い方

```dart
import 'package:url_launcher/url_launcher.dart';

GestureDetector(
  onTap: () {
    launch('https://github.com/tetsufe/state_notifier_sample6/');
  },
  child: Text(
    'GitHubリポジトリはこちら',
    style: TextStyle(
      decoration: TextDecoration.underline,
      color: Colors.blue,
    ),
  ),
),
```


### 4. スクローラブル
ページを縦横にスクロールできるように、SingleChildScrollViewを使います

```dart
return Scaffold(
  body: SingleChildScrollView(
    child: ...
```
