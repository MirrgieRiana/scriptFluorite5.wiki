## 概要

ステートメントを利用することにより、以下のような、
通常予約語と特殊な文法で実現されるような構文が利用可能となる。

- 列挙　`/li a b c d e 40 50 67` = `a, b, c, d, e, 40, 50, 67`
- コマンド的利用　`/me tried to swim in lava` `/git status`
- 特殊な演算子　`/typeof (3, 4, 5)/` `/new Class(args)/`
- 制御　`/break` `/return`
- 変数宣言 `/var ($a : Integer = 45), $b, $c`
- 制御構文
  - `/if ($a) {b} else {c}`
  - `/if ($a) {b} else /if ($c) {d} else {e}`
  - `/for (/var $i = 0; $i < 10; $i++) {operations}`
  - `/try {operations} catch (e : Exception) {operations}`
  - `/synchronized (lock) {operations}`
  - `/switch (value) case 5 {} case 6 {} case 7 {}`
- メンバ定義
  - `/function A(arg) { /return $arg + 1; }`
  - `/class A extends B implements C, D { declarations }`
  - `/class A extends B implements C, D { declarations }`

ステートメントは文法上は任意長の引数を空白で区切って取るが、`/`により終了位置を指定できる。
また、文として利用する場合は次のように`;`を用いて終了を示せば明示的に閉じなくても混乱はない。

    /class A extends B implements C, D
    {
        /function public static final sin(arg : Number)
        {
            /if ($condition) {
                operation();
            } else {
                operation2();
            };
            /return Math::sin($arg);
        };
    };

これは丁度、C言語の構造体の文法と類似している。

    /struct Human {
        /var age;
        /var length;
    };

終了を明示したステートメントは、

## 文法

- ステートメントは`/`の次に1つの識別子と0個以上の**ステートメント要素**が並び、最後に「識別子が後置されていない`/`」が来てもよいものである。
- ステートメント要素は、カンマで区切られた1個以上の**ステートメント因子**が並んだもの、もしくはステートメントである。
- ステートメント因子は、変数参照およびアクセス演算子が許可された因子である。
