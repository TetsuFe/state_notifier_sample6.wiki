

## json_serializable を併用する場合
https://pub.dev/packages/json_serializable

```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:json_annotation/json_annotation.dart';

part 'story.freezed.dart';
part 'story.g.dart';

@freezed
abstract class Story with _$Story {
  factory Story({
    @required int id,
    @required String title,
    @required String summary,
    @required String thumbnailImagePath,
    @required bool isRead,
  }) = _Story;

  factory Story.fromJson(Map<String, dynamic> json) => _$StoryFromJson(json);
}

```

fromJsonだけ書いておけばtoJsonもつくられるらしい。

https://pub.dev/packages/freezed#fromjsontojson

コード生成

```zsh
$ flutter pub pub run build_runner build --delete-conflicting-outputs
```

たまに失敗する時があるので、その時は自動生成されたコードを一旦削除してやり直すと良い。