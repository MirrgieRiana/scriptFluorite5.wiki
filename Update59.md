# Fluorite 5.9.* ~ Core Update ~

特に記述がなければ、すべて標準VMに依存する。

# ■■■■■■■■■■文法関連■■■■■■■■■■

## 全角演算子がUnicode16サロゲートペアに対応

全角演算子がサロゲート文字に対応した。
これにより、携帯電話絵文字なども全角演算子となれるようになった。

```
\
$"_operatorMultibyte_𩸽" = $c, $a, $b :> $a + $b;
4 𩸽 5
\ = 9

\/length "𩸽"\ = 2
```

## `>>`演算子のバグ修正

辞書名の綴りが治った。

## 右`...`演算子の追加

インクリメントと同優先順位で`...`が追加された。

VMによっては`(a : Number, b... : String)`のように利用可能。
標準VMでは現在利用無し。

## 置換可能文字列中の値埋め込みの仕様変更

括弧を空にしてもよくなった。

`\"$()"\ = <Void>`

## カンマ・セミコロンの仕様変更

項に虚無が許されるようになった。

```
\1, 2, , 4, 5\ = 1, 2, 4, 5
\1; ; 2;\ = 2
\; ; 1; ; ; ; ;\ = 1
```

また、セミコロン区切りにおいて、虚無が指定されている項は戻り値として無視されるが、
何かしら構文がある場合のvoidは無視されない。

```
\$a = ()\ = <Void>

\1; ; ; ;\ = 1
\1; ; ; ();\ = <Void>
\1; ; ; $a;\ = <Void>
```

## 式デリミタの仕様変更

空の`\\`は、間にスペースを挟んでもよくなった。

`\ \ = \\`

# ■■■■■■■■■■標準VM関連■■■■■■■■■■

## VM初期化時の動作小変更

VM初期化時ににMath.randomを使わないようになった。

変数を置くための場所であるフレームは、これまでデバッグ用にIDを乱数で生成していた。
これが連番になったことで、乱数を使わないようになった。

## toBoolean追加

論理値として評価する際、`toBoolean`メソッドを参照するようになった。

```
\
/class AlwaysFalse extends Boolean {
  $class::toBoolean = $this :> false;
};
/class AlwaysTrue extends Boolean {
  $class::toBoolean = $this :> true;
};""\

\/new AlwaysFalse(true)/ ? "T" : "F"\ = F
\/new AlwaysFalse(false)/ ? "T" : "F"\ = F
\/new AlwaysTrue(true)/ ? "T" : "F"\ = T
\/new AlwaysTrue(false)/ ? "T" : "F"\ = T
```

## 項にベクターを入れて演算子を呼び出したときの動作変更

ベクターがそのまま引数に入るようになった。

```
\
$_operatorPlus = $c, $a, $b :> [[$a], [$b]];
(1, 2, 3) + (4, 5)
\ = [[1, 2, 3], [4, 5]]
```

今までは、最初の2つのスカラーが上の`$a`と`$b`に入っていた。

## 関数フォーマットの変更

引数一つ一つが型情報を持つようになった。

```
\
/class A {
  $class::method = $this, $a : Number :> $a * 10;
};
$a = /new A({})/; ""\

\$a.method(4)\ = 40
\$a.method(false)\ : [No such method: method(A, Boolean)/A]
```

ただし、関数をオブジェクトのメソッド形式ではなく直接呼び出した場合は、
型を無視して関数を起動出来てしまう。

## テーブルプレフィクスの仕様変更

先頭の`_`が消えた。

```
\
$decoration_color = $col, $text :> [$col, $text];
%color(red){TEXT!}
\ = [TEXT!, red]
```

以前は`_decoration_color`だった。
これは`function`や`class`などの別のプレフィクスも同様である。

## 演算子オーバーロードの仕様変更

2種類の演算子編集が出来るようになった。

### メソッド型演算子オーバーロード

演算子は、`_`が前置された演算子辞書名のメソッド呼び出しとして扱われる。
また、第一引数では文脈を表すオブジェクトが取得できる。

```
\
$_operatorGreater2 = $c, $a, $b :> [$c, $a, $b];
10 >> 20
\ = [get, 10, 20]
```

メソッドなので、型によりオーバーロードが可能である。
演算子では左右のどの辺のクラスに関数実体があってもよい。

```
\
/class A {
  $class::_operatorGreater2 = $c, $this, $b :> [$c, $this, $b];
};
/new A({val: 10})/ >> 20
\ = [get, {val: 10}, 20]
```

変数は、次の2つの記法により解決される。`<Context>`部分には`get`などの文脈を表す文字列が入る。

- `_operatorGreater2`
- `_<Context>_operatorGreater2`

### 演算子上書き（Coremod）

演算子の動作を根底から書き換えてしまう。
これにより、各項は単なる値ではなくコードとして渡され、
文脈依存の構文を書いたり複数回の評価を可能とする。

```
\
$_get_core_operatorGreater2 = $c, $a, $b :>
  &(
    *$a.bind($c::scope) * *$b.bind($c::scope)
  );

10 >> 20
\ = 200
```

第一引数には呼び出し元のスコープなどが取得できるオブジェクトが渡され、
以降の引数に`bind`するとポインタが得られる。
得られたポインタを解凍することで、値を得ることができる。
また、項をコードとして扱うことで、スコープや評価回数の操作ができる。

演算子上書きを行った場合、通常の演算子オーバーロードは機能しない。

変数は、次の2つの記法により解決される。`<Context>`部分には`get`などの文脈を表す文字列が入る。

- `_core_operatorGreater2`
- `_<Context>_core_operatorGreater2`
- `_<Context>_core`

## 全角演算子の仕様

全角演算子は関数呼び出しではなく、演算子扱いとなった。
その関係上、変数名に`_operatorMultibyte_`か`_leftMultibyte_`が必要となった。

```
\$"_operatorMultibyte_𩸽" = $c, $a, $b :> $a + $b;
10 𩸽 20\ = 30
```

通常の演算子と同様、Coremodを作ることもできる。
ただし、*例では右辺に`$a`を持ってきても引数は読み込めず、スコープ操作APIは未実装である*。

```
\$"_core_operatorMultibyte_→" = $c, $a, $b :> &(
  /call operatorColonGreater (*$a.bind($c::scope)) (*$b.bind($c::scope))/
); ""\

\$a = ($a : Number) → (50)\ = <Function: a : Number>

\$a(10)\ = 50
```

## 組み込み演算子の変数化

標準の演算子（例：`1 + 2`のoperatorPlus）は、
多くがハードコーディングによる実装ではなく、変数となった。

これによって、演算子実装の実体をオブジェクトとして取得可能になった。

```
\$_get_operatorPlus => join3\
=
<FunctionNative: Value, Number, Number>
<FunctionNative: Value, String, Value>
<FunctionNative: Value, Value, String>
```

また、代入することで機能を消去したり変更したりできる。

## 変数によるメソッド解決の仕様変更

変数に関数のベクターを置くと、全ての要素によってオーバーロードできるようになった。
上の例と同様である。

## ヒアドキュメントの文字列部分の仕様変更

型が独自のText型となった。

`\/typeof %{text}\ = <Type: Text>`

また、省略時にはvoidではなくnullが得られるようになった。

`\%;\ = <Null>`

## ヒアドキュメント関数の引数順序の変更

第一引数にTextが来て、その後に括弧内が続くようになった。

```
\
$color = $text, $args :> [$text, $args];

%color(red){TEXT!}
\ = [TEXT!, red]
```

# ■■■■■標準VMライブラリ関連■■■■■

## ストリーム演算子の右辺の仕様変更

`->` `=>`演算子で右辺にメソッドを置けるようになった。

```
\
Hello, World -> length
\ = 5, 5
```

## `==`演算子の内部実装の仕様変更

JavaScriptの`===`演算子を内部で使うようになった。

## いくつかの演算子で論理値評価にtoBooleanを使っていない問題の解消

次の演算子がtoBooleanに対応した。
例において`$a`は`toBoolean`メソッドをオーバーライドすると論理値としての評価結果を変更できる。

- leftExclamation　`!$a`
- operatorPipe2　`$a || true`
- operatorAmpersand2　`$a && false`
- operatorQuestionColon　`$a ?: 5`
- ternaryQuestionColon　`$a ? 1 : 4`

## スコープ生成の仕様変更

bracketsRoundしかスコープを明示的に生成しなくなった。
変数のスコープを限定するには`()`で囲わないといけない。
すなわち、`()`は文レベルにおいてC言語の`{}`に相当する。

なお、`{}`は常に連想配列生成の動作をする。

## `::`演算子の左辺の仕様変更

`::`演算子が左辺をクラス名としても評価するようになった。

`$class_String::length`を`String::length`と記述できる。

## 変数の中にキーワードが入っていた場合の自動スコープ解決時の問題の修正

`hash[key]`時に左辺が変数参照により得られたキーワードだった場合、
それ以上キーワードを変数解決しないように変更。

```
\
$hash = {a: 8};
hash[a] // ←$を省略できる。
\\
$a = hash;
$a[a]
\
```

これまでは`$a = a; a[1]`のような場合に問題が起こっていた。

## throwとtry-catchステートメントの仕様変更

catchが特定の型のものだけを取るようになった。
また、throwはあらゆる型を投げられるようになった。

```
\/try { /throw 50; }
catch (e) { "caught" };
\ = caught

\/try { /throw 50; }
catch (e : String) { "caught" };
\ : Error

\/try { /throw 50; }
catch (e : Number) { "caught" };
\ = caught
```

## これまでの処理のステップ数や最大ステップ数が得られるコマンドの追加

以下のコマンドで取得できる。

```
\/loopCount/\ = 2
\/loopCapacity/\ = 50000
```

## 範囲演算子の仕様変更

左辺が大きい場合、カウントダウンするようになった。

`\5 ~ 1\ = 5, 4, 3, 2, 1`

## 論理値を扱う演算子の仕様変更

論理値を受け取る項では基本的にどのようなオブジェクトでも受け付けるようになった。
また、そのような項を論理値に変換するために`toBoolean`が呼び出される。

## 配列のランダムな要素を得る関数の追加

次の関数は、配列の要素をランダムに得ることができる。
なお、複数個抽出する場合でも順序は維持される。

```
\[1, 2, 3].random(2)\ = [1, 2] | [1, 3] | [2, 3]
\[1, 2, 3].random()\ = 1 | 2 | 3
\1, 2, 3 => random\ = 1 | 2 | 3  ※非推奨
```

## `d(2, 6)`ができない問題の修正

可能になった。

## 大量のメソッド追加・コマンドの削除

これまではコマンドなどで利用可能だったパラメータの取得などが、メソッドに変更された。

- `Array#random(a : Number) : Value`　a個の要素をランダムに順序を変えずに得る。
- `Array#random() : Value`　ランダムな1個の要素を得る。
- `Code#bind(Scope) : Pointer`　結合してポインタを返す。
- `Pointer#code() : Code`　コードを得る。
- `Pointer#scope() : Scope`　スコープを得る。
- `Entry#key() : Keyword`　キーを得る。
- `Entry#value() : Value`　値を得る。
- `Array#length() : Number`　要素数を得る。
- `String#length() : Number`　文字列長を得る。
- `Hash#keys() : Value`　ハッシュキーのベクターを得る。
- `Type#super() : Type`　スーパークラスを得る。
- `Type#name() : String`　クラス名を得る。

## 組込のtoStringの引数の仕様変更

あるクラスのtoStringやtoBoolean（例えば`Number#toString`）は、
第一引数がその型である（`($this : Number)`）ようになった。

セキュリティが少し上昇した。

# ■■■■■■■■■■その他■■■■■■■■■■
