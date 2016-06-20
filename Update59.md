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

メソッドなので、オーバーロードが可能である。
演算子では左右のどの辺のクラスに関数実体があってもよい。

```
\
/class A {
  $class::_operatorGreater2 = $c, $this, $b :> [$c, $this, $b];
};
/new A({val: 10})/ >> 20
\ = [get, {val: 10}, 20]
```

### 演算子上書き（Coremod）

演算子の動作を根底から書き換えてしまう。
これにより、各項は単なる値ではなくコードとして渡され、
文脈依存の構文を書いたり複数回の評価を可能とする。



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

# ■■■■■■■■■■その他■■■■■■■■■■
