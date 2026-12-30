# 演算子の定義

## 前置・中置・後置演算子

```
operator twice (num) as (x)
    return x * 2

operator (num) plus (num) as (x, y)
    return x + y

operator (num) squared as (x)
    return x ^ 2

print(twice 3)    //6
print(3 plus 4)   //7
print(3 squared)  //9
```

`operator`に続けて, 演算子の名前と引数の型を使用時と同じ順番で記述します.
`as`の後には引数の名前を左から順に指定します.

| 種類 | 定義 | 使用例 |
|---|---|---|
| 前置 | `twice (num)` | `twice 3` |
| 中置 | `(num) plus (num)` | `3 plus 4` |
| 後置 | `(num) squared` | `3 squared` |

## オーバーロード

```
operator (str) plus (str) as (x, y)
    return x + y

print("L" plus "IG")  //LIG
```

演算子の位置が同じで引数の型の並びが異なる場合, 同じ名前の演算子を複数定義できます.

## 組み込み演算子の拡張

```
object Point {
    public:
        num x

        function Point(num) as (value)
            x = value
}

operator (*Point) + (*Point) as (a, b)
    return & Point(a.x + b.x)

comparison (*Point) < (*Point) as (a, b)
    return a.x < b.x

p = & Point(1)
q = & Point(2)
r = p + q
print(r.x)    //3
print(p < q)  //true
```

`+`や`<`などの組み込み演算子を, 組み込みの演算がない型の組に対して定義できます. 優先順位は元の演算子と同じです.
`==`と`!=`は定義しても使用されず, 常に組み込みの比較が行われます.

## 比較演算子

```
comparison (num) lt (num) as (x, y)
    return x < y

print(1 lt 2 lt 3)  //true
```

`comparison`で定義した演算子は真偽値を返す必要があります.
[組み込み演算子](../operators.md)と同様に比較を連結できます.

## 優先順位

- 後置演算子は累乗より先に計算されます.
- 前置演算子は単項の`+`, `-`と同じ優先順位です.
- 新しく定義した中置演算子は加減算より後, 比較より先に計算されます.
- 比較演算子は組み込みの比較演算子と同じ優先順位です.
