StateNotifier<T>.stateはprotectedなのですが、debugStateというプロパティもあり、テストをするときにはこれを利用します。

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_state_management/story_state_notifier.dart';
import 'package:flutter_state_management/story.dart';

void main() {
  test('StoryStateNotifier test', () {
    final story = Story(
        id: 1,
        title: 'テスト',
        summary: 'テストです',
        thumbnailImagePath: 'assets/story/1/hokuma.jpg',
        isRead: false);
    final storyStateNotifier = StoryStateNotifier(story);
    storyStateNotifier.markAsRead();
    expect(
      storyStateNotifier.debugState,
      story.copyWith(isRead: true),
    );
  });
}
```

### 参考サイト
- https://qiita.com/_masaokb/items/fe77495db0aeba226d2a


## Widgetの取得
CheckBoxの値を取得するなどの際に、Widgetが欲しい時がある

参考: https://github.com/flutter/flutter/blob/master/packages/flutter/test/material/checkbox_test.dart

```dart
expect(tester.widget<Checkbox>(find.byType(Checkbox)).value, false);
```

## Navigator

### oush, pop
- pushは普通にボタンを押す操作などをすればOK
  - その後、await test.pumpAndSettle();
- popはtester.pageBack()を使う
  - https://api.flutter.dev/flutter/flutter_test/WidgetTester/pageBack.html

### 遷移したかどうかのテスト
https://stackoverflow.com/questions/50704647/how-to-test-navigation-via-navigator-in-flutter


## 画像
Image.networkはHttpClientがモックであるため、400や404になるらしい

参考: https://qiita.com/kasa_le/items/9ab139f11bce1ce24235

pubspec.yaml
```yaml
dev_dependencies:
  image_test_utils: ^1.0.0
```

widget_test.dart
```dart
import 'package:image_test_utils/image_test_utils.dart';

void main() {
  testWidgets('image.network test',
      (WidgetTester tester) async {
    provideMockedNetworkImages(() async {
      // 普通にテストできる
```



## ProviderとMockitoを使ったテスト

```
import 'package:flutter_state_management/user_question_chat/models/user_question_chat_api.dart';
import 'package:flutter_state_management/user_question_chat/widgets/user_question_chat.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';
import 'package:provider/provider.dart';

class MockUserQuestionChatApi extends Mock implements UserQuestionChatApi {}

void main() {
  testWidgets('chat list displaying widget test', (tester) async {
    tester.pumpWidget(
      # ここでテストしたいコードに出てくる型を指定
      Provider<UserQuestionChatApi>(
        child: MessageListView(),
        # 実際に注入するのは Mock
        create: (context) => MockUserQuestionChatApi(), 
      ),
    );
  });
}
```

## textDirection関係のwarning

https://stackoverflow.com/questions/53676526/textdirection-null-assert-is-not-null-listtile