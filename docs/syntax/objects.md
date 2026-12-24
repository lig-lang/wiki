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

### デストラクタ

```lig
function ~Hero()
    print("end")
```

オブジェクトの名前の先頭に`~`をつけた関数をデストラクタと呼びます.
インスタンスの破棄時に実行されます.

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

同じインスタンスのメソッドの内部では, インスタンス変数の名前のみで参照, 代入できます.

## メソッドの呼び出し

```lig
a.damage(10)
```

インスタンスのポインタとメソッドの名前を`.`でつなぎ, 引数を渡すことでメソッドを呼び出します.

## 継承

```lig
object Mage from Hero {
    public:
        num mp
}
```

オブジェクトの定義時に`from`に続けて他のオブジェクトの名前を指定することで, その性質を引き継ぐことができます. これを継承と呼びます.

このとき, Heroを親, Mageを子と呼びます.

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
