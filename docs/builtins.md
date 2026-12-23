# 組み込み関数

組み込み関数は、`import` せずに使えます。例えば、カンマで区切った文字列を分けて、要素数を表示してみましょう。

```
colors = & split("red,green,blue", ",")
print(count(colors))       // 3
print(colors[1])           // green
print(join(colors, " / ")) // red / green / blue
```

`split` は新しいベクトルを作ります。変数に代入するときは `&` を付けて、そのベクトルへのポインタを受け取ります。`count` が返す数や `join` が返す文字列は、そのまま代入できます。

このページでは、**戻り値**の欄に「ベクトル」「インスタンス」「入出力結果」とある場合に、代入時の `&` が必要です。入出力結果もベクトルです。

[表示と入力](#console) · [型変換と書式](#convert) · [数と乱数](#numbers) · [文字列](#strings) · [ベクトルと文字列](#sequences) · [コピー](#copy) · [ファイル](#files) · [数学と行列](#math)

<a id="console"></a>

## 表示と入力

| 呼び出し | 戻り値 | 動作 |
| --- | --- | --- |
| `print(x)` | なし | x を表示し、最後に改行する |
| `put(x)` | なし | 改行せずに x を表示する |
| `warn(x)` | なし | 標準エラー出力に x を表示し、改行する |
| `input()` | 入出力結果 | 標準入力から1行読み、末尾の改行を除く |
| `input(prompt)` | 入出力結果 | 文字列 prompt を表示してから1行読む |
| `args()` | ベクトル | 実行時に渡した引数を文字列の並びで返す |
| `exit(code)` | なし | 0〜255 の整数を終了コードとしてプログラムを終了する |

### 入出力結果の読み方

`input` とファイルの読み書きでは、まず `["ok"]` で成功したかを確認します。成功したときは `["value"]`、失敗したときは `["reason"]` が使えます。

```
result = & input("名前を入力してください > ")
if result["ok"]
    print("こんにちは、" + result["value"] + "さん")
else
    warn(result["reason"])
```

例えば「花子」と入力すると、`result["value"]` は文字列 `"花子"` になります。入力が終わっていてもう読めない場合は、`result["ok"]` が `false` になります。

<a id="convert"></a>

## 型変換と書式

| 呼び出し | 戻り値 | 動作 |
| --- | --- | --- |
| `tonum(s)` | 数 | 数を表す文字列を数に変換する |
| `cantonum(s)` | bool | 文字列を数に変換できるか調べる |
| `tostr(x)` | 文字列 | 値を文字列に変換する |
| `cantostr(x)` | bool | 値を文字列に変換できるか調べる。関数値は変換できない |
| `pad(s, n)` | 文字列 | 表示幅が n に足りない分を空白で埋める。長い文字列は切り詰めない |

```
s = "1200"
if cantonum(s)
    price = tonum(s) + 50
    print(tostr(price, "sep": ",") + " 円")  // 1,250 円
```

数を表示するとき、`"digits"` で小数点以下の桁数を、`"sep"` で整数部を3桁ずつ区切る文字列を指定できます。`pad` の既定は左寄せです。

```
print(tostr(1234.5, "digits": 2, "sep": ","))  // 1,234.50
print("|" + pad("42", 5) + "|")                  // |42   |
print("|" + pad("42", 5, "align": "right") + "|") // |   42|
```

<a id="numbers"></a>

## 数と乱数

| 呼び出し | 戻り値 | 動作 |
| --- | --- | --- |
| `abs(x)` | 数 | 絶対値 |
| `sqrt(x)` | 数 | 0 以上の数の平方根 |
| `floor(x)` | 数 | x 以下で最大の整数 |
| `ceil(x)` | 数 | x 以上で最小の整数 |
| `round(x)` | 数 | 最も近い整数。ちょうど中間なら 0 から遠い方 |
| `random()` | 数 | 0 以上 1 未満の乱数 |
| `randint(a, b)` | 数 | 整数 a 以上、整数 b 以下の整数乱数 |
| `seed(n)` | なし | 整数 n で乱数列を初期化する |

```
print(floor(-2.5))  // -3
print(ceil(-2.5))   // -2
print(round(-2.5))  // -3
print(randint(1, 6))
```

<a id="strings"></a>

## 文字列

| 呼び出し | 戻り値 | 動作 |
| --- | --- | --- |
| `contains(s, t)` | bool | s に t が含まれるか調べる |
| `startswith(s, t)` | bool | s が t で始まるか調べる |
| `endswith(s, t)` | bool | s が t で終わるか調べる |
| `find(s, t)` | 数 | t が最初に現れる位置を 0 から数える |
| `replace(s, before, after)` | 文字列 | before をすべて after に置き換える |
| `split(s, sep)` | ベクトル | sep で区切る |
| `join(v, sep)` | 文字列 | 文字列だけを含むベクトル v の各要素を sep でつなぐ |
| `trim(s)` | 文字列 | 前後の空白を取り除く |
| `upper(s)` | 文字列 | 大文字に変換する |
| `lower(s)` | 文字列 | 小文字に変換する |

`find` は見つからないと Error になります。見つかるか分からない場合は、先に `contains` で確認できます。

```
name = trim("  main.lig  ")
if contains(name, ".")
    print(find(name, "."))  // 4
print(replace(name, ".lig", ".txt"))  // main.txt
```

`split` の区切り文字列と、`replace` の置換前の文字列には、空でない文字列を指定します。

<a id="sequences"></a>

## ベクトルと文字列

以下の表で、x はベクトルへのポインタまたは文字列、v はベクトルへのポインタです。

| 呼び出し | 戻り値 | 動作 |
| --- | --- | --- |
| `count(x)` | 数 | 要素数または文字数を数える |
| `sum(v)` | 数 | 数の合計を求める。空なら 0 |
| `min(x)` | 選んだ要素 | 最小の要素を返す |
| `max(x)` | 選んだ要素 | 最大の要素を返す |
| `sort(x)` | ベクトルまたは文字列 | 昇順に並べる |
| `reverse(x)` | ベクトルまたは文字列 | 順序を逆にする |
| `set(x, i, value)` | ベクトルまたは文字列 | i 番目を value に置き換える。ベクトルでは既存の要素名も指定できる |
| `append(x, value)` | ベクトルまたは文字列 | 末尾に value を1つ追加する |

`sort`、`reverse`、`set`、`append` は元の内容を保ち、処理した結果を返します。文字列に対する `set` と `append` では、value に1文字を指定します。

```
a = & [3, 1, 2]
b = & append(a, 4)
c = & sort(b)
print(count(a))  // 3
print(count(b))  // 4
print(b[0])      // 3
print(c[0])      // 1

s = append("LI", "G")
print(s)         // LIG
```

### 比較の基準を指定する

`min`、`max`、`sort` では数同士、または文字列同士を比較します。`"key"` に関数を指定すると、各要素をその関数に渡し、戻り値を比較します。

```
words = & ["blue", "red", "green"]
shortest = min(words, "key": count)
print(shortest)  // red
```

ここで比較するのは文字数の 4、3、5 です。`min` は最小の文字数を持つ元の要素 `"red"` を返します。`min` と `max` には要素が1つ以上必要です。

<a id="copy"></a>

## コピー

| 呼び出し | 戻り値 | 動作 |
| --- | --- | --- |
| `veccopy(v)` | ベクトル | v の要素をコピーする |
| `objcopy(p)` | インスタンス | p が指すインスタンスのフィールドを同じ型の新しいインスタンスにコピーする |

```
a = & [10, 20]
b = a
c = & veccopy(a)
b[0] = 99
print(a[0])  // 99
print(c[0])  // 10
```

`b` と `a` は同じベクトルを指します。`c` は別のベクトルを指します。どちらのコピー関数でも、要素やフィールドにポインタが入っているときは、そのポインタがコピーされるため、指す先は共有されます。

<a id="files"></a>

## ファイル

path にはファイルのパスを文字列で指定します。読み書きの結果は [入出力結果の読み方](#console) と同じ形式です。

| 呼び出し | 戻り値 | 動作と成功時の `["value"]` |
| --- | --- | --- |
| `exists(path)` | bool | ファイルが存在すれば `true`。ディレクトリは対象外 |
| `readfile(path)` | 入出力結果 | UTF-8 のテキスト全体を文字列で返す |
| `readlines(path)` | 入出力結果 | 各行から改行を除いた文字列を並べたベクトルへのポインタを返す |
| `writefile(path, s)` | 入出力結果 | ファイルを作成し、既存なら上書きする。成功時は `true` |
| `appendfile(path, s)` | 入出力結果 | 末尾に追記し、ファイルがなければ作成する。成功時は `true` |

```
result = & readlines("data.txt")
if result["ok"]
    lines = result["value"]
    print(count(lines))
else
    warn(result["reason"])
```

`lines` に代入する時点で `result["value"]` はすでにポインタなので、ここには `&` を付けません。

<a id="math"></a>

## 数学と行列

| 呼び出し | 戻り値 | 動作 |
| --- | --- | --- |
| `mlexp(x)` | 数 | e の x 乗 |
| `mllog(x)` | 数 | 正の数 x の自然対数 |
| `mldot(a, b)` | 数 | 同じ長さの数値ベクトルの内積 |
| `mlmatvec(m, v)` | ベクトル | 行列 m の各行と v の内積を順に並べる |

```
m = & [[1, 2], [3, 4]]
v = & [5, 6]
result = & mlmatvec(m, v)
print(result[0])  // 17
print(result[1])  // 39
```

1行目は `1 * 5 + 2 * 6`、2行目は `3 * 5 + 4 * 6` です。各行の要素数を v の要素数に合わせます。
