右に付ける演算子やアクセス演算子は等しい結合優先度を持ち、それゆえまとめて定義される。

- `data[5]::value.sin()` = `(  (  (  data[5]  )::value  ).sin  )()`

# 右括弧

次の文法が定義されている。

- `left(content)`
- `left[content]`
- `left{content}`

# アクセス演算子

次の文法が定義されている。

- `left.right`
- `left::right`
- `left#right`

# インクリメント・デクリメント

次の文法が定義されている。

- `left++`
- `left--`

# 可変長引数

次の文法が定義されている。

- `left...`
