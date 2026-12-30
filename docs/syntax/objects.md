# オブジェクトとインスタンス

## オブジェクトの定義

```lig
object Hero {
    private:
        num level
    public:
        num hp

        function Hero(num) as (initial)
            hp = initial
            level = 1

        function damage(num) as (amount)
            hp -= amount
}
```

`object`に続くwordがオブジェクトの名前となります.
`{}`の中にオブジェクトの性質を定義します.

オブジェクトには以下のものを定義できます.

- インスタンス変数
- コンストラクタ
- デストラクタ
- メソッド

### インスタンス変数

```lig
num hp
str name
*vec items
```

型名の後にインスタンス変数の名前を指定します.
インスタンス変数については[変数](variables.md)を参照してください.

### コンストラクタ

```lig
function Hero(num) as (initial)
    hp = initial
    level = 1
```

オブジェクトと同じ名前を持つ関数をコンストラクタと呼びます.
インスタンスの作成時に実行されます.

#### コンストラクタのオーバーロード

```lig
object Hero {
    public:
        num hp

        function Hero(num) as (initial)
            hp = initial

        function Hero()
            hp = 100
}

a = & Hero(50)
b = & Hero()
print(a.hp)  //50
print(b.hp)  //100
```

引数の型の並びが異なるコンストラクタを複数定義できます.

<a id="destructor"></a>

### デストラクタ

```lig
function ~Hero()
    print("end")
```

オブジェクトの名前の先頭に`~`をつけた関数をデストラクタと呼びます.
プログラムの終了時に実行されます. 変数に別の値を代入しても, その時点では実行されません.
`exit`やErrorで終了した場合は実行されません.

### メソッド

```lig
function damage(num) as (amount)
    hp -= amount
```

オブジェクトの内部に定義された, コンストラクタとデストラクタを除く関数をメソッドと呼びます.

## 公開範囲

```lig
private:
    num level
public:
    num hp
```

`private:`以降に定義されたインスタンス変数やメソッドは, そのオブジェクトの内部からのみ使用できます.

`public:`以降に定義されたインスタンス変数やメソッドは, オブジェクトの外部からも使用できます.

指定を省略した場合は`private:`として扱います.

## インスタンスの作成

```lig
a = & Hero(100)
```

オブジェクトに引数を渡すことで, そのオブジェクトの性質を持つインスタンスを作成します.

インスタンスのポインタについては[値の種類](variable.md)を参照してください.

## インスタンス変数の参照と代入

```lig
print(a.hp)
a.hp = 50
```

インスタンスのポインタとインスタンス変数の名前を`.`でつなぐことで, インスタンス変数を参照できます.

インスタンス変数が`=`の左辺にある場合, そのインスタンス変数に値を代入します.

`a.hp += 10`のように, `+=`, `-=`, `*=`, `/=`も使用できます.

同じインスタンスのメソッドの内部では, インスタンス変数の名前のみで参照, 代入できます.

## メソッドの呼び出し

```lig
a.damage(10)
```

インスタンスのポインタとメソッドの名前を`.`でつなぎ, 引数を渡すことでメソッドを呼び出します.

### メソッドを値として扱う

```lig
f = a.damage
f(10)
```

`()`を付けずに記述すると, メソッドを値として変数に代入できます.
`f(10)`は`a.damage(10)`と同じ意味になります.

## インスタンスを関数に渡す

```lig
function show(*Hero) as (h)
    print(h.hp)

show(a)
```

引数の型に`*Hero`のようにオブジェクトの名前を指定すると, そのインスタンスのポインタを受け取ります.
Heroを[継承](#inheritance)したオブジェクトのインスタンスも渡せます.

<a id="inheritance"></a>

## 継承

```lig
object Mage from Hero {
    public:
        num mp
}
```

オブジェクトの定義時に`from`に続けて他のオブジェクトの名前を指定することで, その性質を引き継ぐことができます. これを継承と呼びます.

このとき, Heroを親, Mageを子と呼びます.

### コンストラクタの継承

```lig
m = & Mage(100)
print(m.hp)  //100
```

子にコンストラクタを定義しない場合, 親のコンストラクタが使われます.

### 親のコンストラクタの呼び出し

```lig
object Healer from Hero {
    public:
        num mp

        function Healer(num, num) as (initial, power)
            super.Hero(initial)
            mp = power
}

h = & Healer(100, 30)
print(h.hp)  //100
print(h.mp)  //30
```

子のコンストラクタの中で`super.`に続けて親の名前と引数を記述すると, 親のコンストラクタを呼び出します.
記述しない場合, 親のコンストラクタは呼び出されません.

子のコンストラクタの中に直接記述した場合のみ使用できます. 他のメソッドの中で呼び出すことや, 変数に代入することはできません.

### オーバーライド

```lig
object Mage from Hero {
    public:
        @override
        function damage(num) as (amount)
            super.damage(amount / 2)
}
```

親に定義されたメソッドと同じ名前, 引数の型を持つメソッドを子で再定義することをオーバーライドと呼びます.

オーバーライドするメソッドの直前に`@override`を記述します.

### super

```lig
super.damage(amount / 2)
```

`super.`に続けてメソッドの名前を指定することで, 親に定義されたメソッドを呼び出すことができます.
