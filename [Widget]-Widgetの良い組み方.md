FlutterのUIは複雑になればなるほど、コード量が長くなり、可読性が下がります。

例えば、下のようにSectionが分かれているのにも関わらず、ベタ書きしていることはないですか?

これが実務のコードになるともっと複雑になります。さらに引数などが加わると、可読性がさらに下がります。

## Before

```dart
Widget build(BuildContext context) {
  return Column(
    children: [
      // 文字リスト
      const Text(''),
      const Text(''),
      const Text(''),
      // Containerリスト
      Container(),
      Container(),
      Container(),
      // ColorBoxリスト
      ColoredBox(
        color: Theme.of(context).backgroundColor,
      ),
      ColoredBox(
        color: Theme.of(context).backgroundColor,
      ),
      ColoredBox(
        color: Theme.of(context).backgroundColor,
      ),
    ],
  );
}
```


## After

これを解決するには下のようにSectionごとに切り分ける。

他のページでも共通して使えるcomponentとして使えるならComponent化する。

などを利用して、可読性の高いコードを書こう!!

```dart
Widget build(BuildContext context) {
  return Column(
    children: [
      _textList(), // 文字のリスト
      _containerList(), // contianerリスト
      _colorBoxList(context), // colorBoxリスト
    ],
  );
}

Widget _textList() {
  return Column(
    children: const [
      Text(''),
      Text(''),
      Text(''),
    ],
  );
}

Widget _containerList() {
  return Column(
    children: [
      Container(),
      Container(),
      Container(),
    ],
  );
}

Widget _colorBoxList(dynamic context) {
  return Column(
    children: [
      ColoredBox(
        color: Theme.of(context).backgroundColor,
      ),
      ColoredBox(
        color: Theme.of(context).backgroundColor,
      ),
      ColoredBox(
        color: Theme.of(context).backgroundColor,
      ),
    ],
  );
}
```