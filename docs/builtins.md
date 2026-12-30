# 組み込み関数

<a id="console"></a>

## 標準入出力

| 関数 | 説明 |
|---|---|
| `print(x)` | xを出力し, 改行します. |
| `put(x)` | xを出力します. |
| `warn(x)` | 標準エラー出力にxを出力し, 改行します. |
| `input()` | 標準入力から1行読み込みます. |
| `input(s)` | 文字列sを出力した後, 標準入力から1行読み込みます. |
| `readkey()` | Enterキーを待たずに, 押されたキーを1つ読み込みます. |

```lig
result = & input("> ")
if result["ok"]
    print(result["value"])
else
    warn(result["reason"])
```

`input`の戻り値については[入出力結果](#io)を参照してください.

<a id="readkey"></a>

### キーの読み込み

```lig
print("続けるにはEnterキーを押してください")
loop readkey() != "enter"
    print("Enterキーではありません")
print("続けます")
```

`readkey`は, 押されたキーを以下の文字列で返します. 押した文字は画面に表示されません.

| キー | 戻り値 |
|---|---|
| ↑ ↓ ← → | `"up"` `"down"` `"left"` `"right"` |
| Enter | `"enter"` |
| Esc | `"esc"` |
| Backspace | `"backspace"` |
| Delete | `"delete"` |
| 文字 | その文字. スペースキーは`" "` |

- TabやF1など, 表にないキーは無視して待ち続けます.
- 待っている間にCtrl+Cを押すと, プログラムが終了します.
- `lig main.lig < in.txt`のように, 標準入力が端末でない場合はErrorになります. `input`は端末でなくても使用できます.

項目の選択には, 標準ライブラリの[ui.lig](stdlib/ui.md)を使用できます.

<a id="screen"></a>

### 画面の制御

`print`や`put`で制御用の文字列を出力すると, 文字の色などを変更できます.

```lig
print("\u{1b}[31m赤い文字\u{1b}[0m")
```

<a id="convert"></a>

## 型変換

| 関数 | 戻り値 | 説明 |
|---|---|---|
| `tonum(s)` | num | 文字列を数に変換します. |
| `cantonum(s)` | bool | 文字列を数に変換できるか調べます. |
| `tostr(x)` | str | 値を文字列に変換します. |
| `cantostr(x)` | bool | 値を文字列に変換できるか調べます. |

### 数の文字列への変換

```lig
print(tostr(1234.5, "digits": 2, "sep": ","))
//1,234.50
```

`tostr`によって数を文字列に変換するとき, 以下の引数を指定できます.

- `"digits"` 小数点以下の桁数
- `"sep"` 整数部分を3桁ごとに区切る文字列

<a id="numbers"></a>

## 数学

| 関数 | 戻り値 | 説明 |
|---|---|---|
| `abs(x)` | num | 絶対値 |
| `sqrt(x)` | num | 平方根 |
| `exp(x)` | num | eのx乗 |
| `log(x)` | num | xの自然対数（xは正の数） |
| `floor(x)` | num | x以下の最大の整数 |
| `ceil(x)` | num | x以上の最小の整数 |
| `round(x)` | num | xに最も近い整数 |

`round`は最も近い整数が2つ存在する場合, 絶対値の大きい方を返します.

```lig
print(floor(-2.5))  //-3
print(ceil(-2.5))   //-2
print(round(-2.5))  //-3
```

## 乱数

| 関数 | 戻り値 | 説明 |
|---|---|---|
| `random()` | num | 0以上1未満の乱数 |
| `randint(a, b)` | num | a以上b以下の整数乱数 |
| `seed(n)` | なし | 乱数のシード値を設定します. |

a, b, nには整数を指定します.

<a id="strings"></a>

## 文字列

| 関数 | 戻り値 | 説明 |
|---|---|---|
| `contains(s, t)` | bool | sにtが含まれるか |
| `startswith(s, t)` | bool | sがtから始まるか |
| `endswith(s, t)` | bool | sがtで終わるか |
| `find(s, t)` | num | sにおいてtが最初に現れる位置 |
| `replace(s, a, b)` | str | sに含まれるaをすべてbに置換した文字列 |
| `split(s, t)` | ベクトルの実体 | sをtで分割したベクトル |
| `join(v, t)` | str | vの各要素をtで連結した文字列 |
| `upper(s)` | str | 大文字に変換した文字列 |
| `lower(s)` | str | 小文字に変換した文字列 |
| `trim(s)` | str | 前後の空白を取り除いた文字列 |
| `pad(s, n)` | str | 表示幅がnになるように空白を追加した文字列 |

`find`は先頭を0として数えます. 該当する文字列が存在しない場合はErrorとなります.

```lig
a = & split("red,green,blue", ",")
print(a[1])            //green
print(join(a, "-"))    //red-green-blue
```

### pad

```lig
print(pad("abc", 5, "align": "left"))
print(pad("abc", 5, "align": "right"))
```

`"align"`によって文字列を揃える位置を指定できます.

- `"left"` 左揃え（省略時）
- `"right"` 右揃え

指定された表示幅を超えている場合, 文字列はそのまま返されます.

<a id="sequences"></a>

## ベクトル・文字列

以下の関数はベクトルと文字列の両方に使用できます.

| 関数 | 説明 |
|---|---|
| `count(x)` | 要素数を返します. |
| `min(x)` | 最小の要素を返します. |
| `max(x)` | 最大の要素を返します. |
| `sort(x)` | 昇順に並べ替えます. |
| `reverse(x)` | 要素の順番を逆にします. |
| `set(x, i, value)` | i番目の要素をvalueに置き換えます. |
| `append(x, value)` | 末尾にvalueを追加します. |

文字列の場合, 各文字を要素として扱います.

`sort`, `reverse`, `set`, `append`は処理結果を新しいベクトルまたは文字列として返します. 元の内容は変更されません.

```lig
a = & [3, 1, 2]
b = & sort(a)

print(a[0])  //3
print(b[0])  //1
```

### 名前付き要素の置き換え

```lig
a = & ["x": 1, "y": 2]
b = & set(a, "x", 9)
print(b)  //["x": 9, "y": 2]
```

`set`の`i`には, 位置の代わりに要素の名前を指定できます. 存在しない名前を指定するとErrorになります.

<a id="keys"></a>

### 名前付き要素の確認

| 関数 | 戻り値 | 説明 |
|---|---|---|
| `haskey(v, name)` | bool | ベクトルvに名前nameの要素があるか |
| `veckeys(v)` | ベクトルの実体 | 名前付き要素の名前を順に並べたベクトル |

```lig
hero = & ["name": "Koji", 7, "hp": 100]
print(haskey(hero, "hp"))  //true
print(haskey(hero, "mp"))  //false

names = & veckeys(hero)
print(names)  //["name", "hp"]
```

`veckeys`の結果に, 名前のない要素は含まれません.

### 比較基準の指定

`min`, `max`, `sort`には, `"key"`として関数を指定できます.
各要素をこの関数に渡し, 戻り値の型に従って比較します.

| 戻り値の型 | min | max | sort |
|---|---|---|---|
| num | 数が最も小さい要素 | 数が最も大きい要素 | 数の小さい順 |
| str | 辞書順で最初の要素 | 辞書順で最後の要素 | 辞書順 |

数と文字列が混在する場合や, それ以外の型を返す場合はErrorとなります.

```lig
a = & ["blue", "red", "green"]
print(min(a, "key": count))  //red
print(min(a, "key": upper))  //blue
```

`count`は文字数を返すので, 3文字の`"red"`が選ばれます.
`upper`は文字列を返すので, `"BLUE"`, `"RED"`, `"GREEN"`のうち辞書順で最初の`"BLUE"`に対応する元の要素`"blue"`が選ばれます.

比較結果が等しい場合, `min`, `max`は先に現れた要素を返し, `sort`はそれらの要素の順序を保ちます.

### 合計

```lig
a = & [1, 2, 3]
print(sum(a))  //6
```

`sum`はベクトルの各要素の合計を返します.
すべての要素がnum型である必要があります.

<a id="copy"></a>

## コピー

| 関数 | 戻り値 | 説明 |
|---|---|---|
| `veccopy(v)` | ベクトルの実体 | ベクトルをコピーします. |
| `objcopy(p)` | インスタンスの実体 | インスタンスをコピーします. |

```lig
a = & [1, 2, 3]
b = a
c = & veccopy(a)

a[0] = 100

print(b[0])  //100
print(c[0])  //1
```

ベクトルの要素やインスタンス変数にポインタが含まれる場合, そのポインタがコピーされます.

<a id="files"></a>

## ファイル入出力

| 関数 | 説明 |
|---|---|
| `exists(path)` | ファイルが存在するか調べます. |
| `readfile(path)` | ファイル全体を文字列として読み込みます. |
| `readlines(path)` | ファイルを1行ずつ読み込みます. |
| `writefile(path, s)` | ファイルに文字列を上書きします. |
| `appendfile(path, s)` | ファイルの末尾に文字列を追加します. |

pathにはファイルのパスを文字列で指定します.

`exists`はbool型の値を返します.
その他の関数は入出力結果を返します.

<a id="io"></a>

### 入出力結果

`input`, `readfile`, `readlines`, `writefile`, `appendfile`は名前付き要素を持つベクトルを返します.

| 要素名 | 内容 |
|---|---|
| `"ok"` | 処理が成功したかを表す真偽値 |
| `"value"` | 処理の結果（成功時のみ） |
| `"reason"` | 失敗した理由を表す文字列（失敗時のみ） |

成功時の`"value"`は以下の通りです.

| 関数 | 内容 |
|---|---|
| `input` | 入力された文字列 |
| `readfile` | 読み込んだ文字列 |
| `readlines` | 各行を文字列として持つベクトルへのポインタ |
| `writefile` | true |
| `appendfile` | true |

```lig
result = & readlines("data.txt")

if result["ok"]
    lines = result["value"]
    for line in lines
        print(line)
else
    warn(result["reason"])
```

## 実行

| 関数 | 説明 |
|---|---|
| `args()` | 実行時に渡された引数を文字列のベクトルとして返します. |
| `exit(n)` | 終了コードをnとしてプログラムを終了します. |

nには0以上255以下の整数を指定します.

<a id="matrix"></a>

## 行列演算

| 関数 | 戻り値 | 説明 |
|---|---|---|
| `dot(a, b)` | num | ベクトルの内積（同じ要素数） |
| `matvec(m, v)` | ベクトルの実体 | 行列とベクトルの積 |

```lig
m = & [[1, 2], [3, 4]]
v = & [5, 6]

result = & matvec(m, v)

print(result[0])  //17.0
print(result[1])  //39.0
```

行列は各行をベクトルとする二次元ベクトルで表します. 各行の要素数はvの要素数と一致させます.
`dot` と `matvec` は数値を格納順に計算し, 結果の数値は実数です. `dot([], [])` は 0.0 を返します.
