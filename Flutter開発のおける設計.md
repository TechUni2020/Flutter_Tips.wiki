<img width="400" alt="スクリーンショット 2022-09-23 17 54 34" src="https://user-images.githubusercontent.com/75286616/191925619-70546ef9-e5a3-47c5-9d81-81db1764e3ee.png">

### Dataレイヤー

これは単にデータを取得するレイヤーです。 基本的にデータを取得する以外の処理は書きません。

例: FirebaseやAPIなどから取得するなど

```dart
final hogeDataSourceProvider = Provider<HogeDataSource>(
  (ref) => HogeDataSource(ref.watch(hogeProvider)),
);

Future<HogeResponse> getHoge({
return hogehoge;
  });

```

### Domainレイヤー

UseCaseというカプセル(抽象クラスを利用)で統一する。

```dart
abstract class UseCase<Param, Result> {
  Result call(Param param);
}
```

これを使い、Providerには下のように記述する

```dart
final hogeUseCaseProvider = Provider<HogeUseCase>(
  (ref) => HogeUseCase(
    ref.watch(hogeDataSourceProvider),
  ),
);

class HogeUseCase
    extends UseCase<HogeUseCaseParam, Future<HogeModel>> {
  HogeUseCase(this._hogeDataSource);

  final HogeDataSource _hogeDataSource;

  @override
  Future<HogeModel> call(HogeUseCaseParam param) async {
    final response = await _hogeDataSource.getHoge(
      hogehoge: param.hogehoge,
    );
    return HogeModel.fromV1(response);
  }
}
```

## Stateレイヤー

stateレイヤーでは状態管理をし、実際にUIで使われる値になります。

```dart
class HogeState extends StateNotifier<HogeModel> {
  HogeState(this._param, this._getHoge);

  final HogeStateParam _param;
  final GetHogeUseCase _getHoge;

  // `fetch`をoverrideして、UseCaseを介して状態を取得
  @override
  Future<HogeModel> fetch() => _getHoge(
        GetHogeUseCaseParam(
          hogehoge: _param.hogehoge,
        ),
      );
}
```

## UIレイヤー

UIレイヤーでは先ほど用意したStateを購読します。

```dart
class HogePage extends HookConsumerWidget {
  const HogePage({
    Key? key,
  }) : super(key: key);

  @override
  Widget build(BuildContext context, WidgetRef ref) {
  final hoge = ref.watch(hogeStateProvider);

    return ...以下省略;
  }
}
```

## 最後に

Data → Domain → State → UI

の順番に依存していき、1層にしか依存しない&右から左に依存し、左には依存しない。これらのことから、可読性や保守性の担保につながる

参考記事: https://developers.cyberagent.co.jp/blog/archives/36149/