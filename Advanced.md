# 情報

- 仮名表記：　フルオライト 5
- 正式表記：　Fluorite5
  - 別バージョンとの混同の可能性がなければFluorite単体でも可
  - 一般名詞の蛍石やSW2種族のフロウライトと混同する場合は5を付ける
- 表記ぶれ：　Fluorite Script 5, FluoriteScript 5, FluoriteScript5

# 手軽に実行を試す

次の手順でブラウザのみを利用して手軽に実行ができる。

1. PEGJSの[[オンラインでコンパイルが出来るサイト|http://pegjs.org/online]]を開く
1. [[Fluorite5のPRGJSコード|https://raw.githubusercontent.com/MirrgieRiana/scriptFluorite5/master/fluorite5.pegjs]]を開く
1. 2で出てきたテキストをすべてコピーする
1. 1で開いた画面の右下にある**Use results cache**をオンにする
1. 1で開いた画面の左側を一旦全て削除し、3でコピーした内容を貼り付ける
1. 1で開いた画面の右側に色々書くことができる
  - `Hello World!`でハローワールドが出力できる
  - 一旦文字列リテラルを挟む場合は、`\"Hello World!"\`のようにする
  - `\1~20-->($_%3?"":Buzz)+($_%5?"":Fizz)||$_\`でBuzzFizzが動作する

## サンプルコード

[[作ったテストケースを報告する場所|https://github.com/MirrgieRiana/scriptFluorite5/issues/41]]
にあるうちのいくつかのコードは、実際に動かすことができる。
ただし、文法改正が頻繁に行われているので、
古いサンプルコードは動作しない可能性が高い。

# 更新履歴

- [[5.8 -> 5.9 ~ Core Update ~|Update59]]
- [[5.7 -> 5.8 ~ Class Update ~|Update58]]
- テンプレート[[5.? -> 5.? ~ ? Update ~|UpdateTemplate]]

# 文法詳細

最も大まかな分け方としては、全体は**文法**と**VM**に別れている。

## 文法

文法は、*利用する演算子やトークンの定義といった、構文木を組み立てるまでの部分*を担当する。
演算子やリテラルの種類は**辞書名**や**リテラル名**としてVMに渡される。
Fluorite5の文法は、なるべく特定のVMに依存しないように定義される。

- [[メッセージ|Message]]
- 演算子（下ほど高優先度）
  - [[行|Line]]: `1; 2; 3`, `1; 2; 3;`
  - [[矢印・代入|Arrow]]: `a, b, c --> 2d => join2`, `$a :> $a + 1`, `$a = 2;`
  - [[ベクター|Vector]]: `1, 2, 3`, `1, 2, 3,`
  - [[2項演算子|Operator]]（下ほど高優先度）
    - エントリー: `key: value`, `{color: red}`
    - 条件（同優先度）
      - [[3項|Iif]]: `$a != null ? $a::value : null`
      - 2項: `$a ?: $b`, `$a ?? $b`
    - 範囲: `1~10`, `1..10`
    - 論理和: `true || false` `3 | 4`
    - 論理積: `true && false` `3 & 4`
    - 比較: `1 < 2 < 5 < 10 > 4 > 2 > 1 > -2 == -2 < 4 < 7 != 4 <= 5 >= 0`
    - ビットシフト: `1 >> 4` `std::cout << "Hello World!!" << std::endl;`
    - 加減算: `1 - 2 + -3`
    - 乗除算: `1 * 2 / 3 % 5`
    - べき乗: `10 ^ 4`, `2 ^ 0.5`
    - マルチバイト演算子: `$a → {$a + 2}`, `A×B`, `P∪Q`, ```2 `sum` 4```
  - [[前置演算子|Left]]: `-$a`, `@a`, `&$a`, `*$a`, `√2`, ``` `sin` 3.14 ``` `!false`
  - [[後置演算子|Right]]: `data[5]::value.sin()` `$a--;`
  - [[スコープ解決演算子|Variable]]: `$i`, `$("var" + $i)`
- 因子（Factor）
  - [[括弧|Brackets]]: `(formula)`, `[array]`
  - [[合成語（コンポジット）|Composite]]: `2d`, `5.03i`
  - [[数値リテラル|NumberLiteral]]: `100`, `6.02E+23`
  - [[文字列リテラル|StringLiteral]]: `"result=$result"`, `'text'`
  - [[ヒアドキュメント|HereDocument]]: `%{text}`, `%color(red){text}`
  - [[ステートメント|Statement]]: `/if (true) {1} else {2};` `/new Class(args)/.method();`
- [[コメント・空白・文字|Characters and Comments]]

### トピック

- [[ワード演算子|WordOperator]]: ```y `Math::atan2` x```
- [[マルチバイト演算子|MultibyteOperator]]: ```y `Math::atan2` x```

### 予約語

Fluorite5では次の英字は特別な意味を持ち、合成語中で用いることが推奨されない。

- `e` `E`　`x`

これは、`2d+6+4`が`(2d)+6+4`としてパースされるべきであるのに対し、
`2E+6`が`(2E+6)+4`のようにパースされるための特別扱いである。

それ以外は、`if` `try`といった制御構文、`function` `class`といった宣言用構文、
`new` `instanceof`といった演算子を含めてすべて文法上の予約語ではない。

## VM

VMは、主に*構文木の各ノードやリテラル等において、辞書名・リテラル名や子ノード等をもとに処理を行う*。
文法定義では値の生成などを行わないため、リテラルに対応した内部的な値の生成や演算はすべてVMが担う。
また、Fluorite5においてVMはただ一つ存在するものではなく、用途に合ったVMを定義することもできる。

標準のFluorite5では次の2つのVMを実装している。

### 標準VM（standard）

標準VMはクラスとオブジェクトなどの多彩な概念を取り入れ、様々な処理が可能なVMである。
具体的には次のような概念が追加されている。

- tmp
  - 変数 `$name`
  - 配列 `[1, 2, 3]`
  - ハッシュ `{a: 1, b: 2}`
  - ポインタ `func(&($variable))` `*$pointer = $value`
  - ベクター及びストリーム演算子（アロー・矢印演算子） `1~5, 6 --> 2d`
  - 文字列 `'[' + "$value]"`
  - 論理値 `true || false` `1 > 3`
  - ラムダ式 `($a :> $a * 2)(5)` （*ラムダ式演算子の形状は変更の可能性大*）
- データ
  - [[クラス|SVMClass]]
    - [[メソッド|SVMMethod]]
  - [[文字列|SVMString]]
    - [[文字列装飾・ヒアドキュメント|SVMWiki]]
  - [[数値|SVMNumber]]
  - [[ポインタ|SVMPointer]]
  - [[関数|SVMFunction]]
  - [[配列|SVMArray]]
    - [[ベクター|SVMVector]]
      - [[ストリーム（矢印）演算子|SVMStream]]
  - [[連想配列|SVMHash]]
    - [[エントリー|SVMEntry]]
- 動作
  - 基本
    - [[算術演算|SVMArith]]
    - [[論理・比較|SVMLogic]]
    - [[条件演算子|SVMIif]]
  - 応用
    - [[変数|SVMVariable]]
      - [[代入|SVMAssignment]]
    - [[文|SVMLine]]
    - [[演算子オーバーロード|SVMOperatorOverload]]
    - [[特殊な演算子|SVMOperator]]
    - [[例外処理|SVMTry]]
    - [[制御構文|SVMControl]]
    - [[インポート|SVMImport]]
    - [[コンポジット（合成語）|SVMComposite]]
      - [[ダイス|SVMDice]]
      - [[単位計算|SVMUnit]]
      - [[複素数|SVMComplex]]

[[内部構成|SVMInner]]

### 古典VM（classic）

古典VMはごく単純な四則演算とダイス構文のみを非常に短い記述で提供する。

- `1 + 2 - 3 * 4 / 5`
- `-6` `+7`
- `(8)`
- `2d6`
