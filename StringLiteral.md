## 文法

次の形式が利用できる。

- `"text\\ \" \$ \r \n \t"` = `text\ " $ 特殊文字 改行 タブ`　（単語部分はそれが表す1文字）
- `'text\\ \''` = `text\ '`

*前者は内部の変数表記が置換される*。

### 置換

`""`形式の文字列リテラルでは、次のような構文を埋め込むと置換される。

- A `$(formula)`：　formula部分が埋め込まれる。
- B `${formula}`：　formula部分の変数参照が行われる。
- C `$1`：　数値の変数参照が行われる。
- D `$variable`：　変数参照が行われる。

### 利用例

- `"<title>$($a+ " - " + $b)</title>"` = `"<title>" + $a + " _ " + $b + "</title>"`
- `"<title>${"♪"}</title>"` = `"<title>" + $"♪" + "</title>"`
- `"<title>$1</title>"` = `"<title>" + $1 + "</title>"`
- `"<title>$title</title>"` = `"<title>" + $title + "</title>"`
