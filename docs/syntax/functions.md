# 関数

## 関数の定義

```lig
function diff(num, num) as (x, y)
    return x - y
```

`function`に続くwordが関数の名前となります.
関数名に続く`()`の中に引数の型を, `as`に続く`()`の中に引数の名前を同じ順番で指定します.

`return`によって関数の処理を終了し, 後に続く式の値を返します.

引数を持たない場合は`as`以降を省略できます.

```lig
function hello()
    print("Hello")
```

### 値を返さないreturn

```lig
function show(*vec) as (v)
    for x in v
        if x == 0
            return
        print(x)

show( & [1, 2, 0, 3])
//1
//2
```

`return`のみを記述すると, 値を返さずに関数の処理を終了します.
反復や巡回の途中で使用すると, 残りの繰り返しも行いません.

### 定義する位置

```lig
greet()  //Hi

function greet()
    print("Hi")
```

関数, オブジェクト, 演算子は, 定義より前の行でも使用できます.
変数は, 使用する前に代入しておく必要があります.

## 関数の呼び出し

```lig
print(diff(7, 2))  //5
```

引数は左から順に渡されます. この場合, xに7, yに2が代入されます.

### 引数の名前を指定する場合

```lig
print(diff("y": 2, "x": 7))  //5
print(diff(7, "y": 2))       //5
```

引数の名前を文字列で指定し, `:`に続けて値を記述します.
名前を指定しない引数は, 名前を指定する引数よりも前に記述します.

### 引数の展開

```lig
function add(num, num, num) as (x, y, z)
    return x + y + z

a = & [2, 3]
print(add(1, a ...))  //6
print(add(1 .. 3))    //6
```

`...`でベクトルの各要素を, `..`で範囲内の各整数を, それぞれ別の引数として渡します.

### 関数とベクトルの演算

```lig
v = & [7, 2]
print(diff * v)  //5
```

`*`の左辺が関数, 右辺がベクトルへのポインタである場合, ベクトルの各要素を関数の引数として渡します.

`diff * v`は`diff(7, 2)`と同じ意味になります.
`diff(v)`と書いた場合, 渡される引数はポインタ1つです.

## 関数を値として扱う

```lig
f = diff
print(f(7, 2))  //5
```

関数名のみを記述すると, 関数そのものを表します.
関数を引数として受け取る場合は, 型に`func`を指定します.

```lig
function apply(func, num, num) as (op, a, b)
    return op(a, b)

print(apply(diff, 7, 2))  //5
```

## オーバーロード

```lig
function twice(num) as (x)
    return x * 2

function twice(str) as (x)
    return x + x

print(twice(3))    //6
print(twice("3"))  //33
```

引数の型の並びが異なる場合, 同じ名前の関数を複数定義できます. これをオーバーロードと呼びます.

## 特定の引数に対する戻り値の指定

```lig
function factorial(num) as (n)
    return n * factorial(n - 1)

factorial(0) = 1

print(factorial(4))  //24
```

関数の定義後に, 特定の引数に対する戻り値を指定できます.
ここでは`factorial(0)`が呼び出されると, 関数の中の処理を行わずに1を返します.

この指定は引数の名前を付けずに呼び出した場合に適用されます.
