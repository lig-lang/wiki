# オブジェクトとインスタンス

HP が 100 の勇者を2人作って、片方だけがダメージを受けたとします。もう片方の HP はどうなるでしょうか。

まず、勇者が持つデータと、ダメージを受けたときの処理を `Hero` という**オブジェクト**にまとめます。そこから作った勇者一人ひとりが**インスタンス**です。

このページのコードは、上から順に同じファイルに書き足して実行できます。

## オブジェクトを定義する

```
object Hero {
    public:
        num hp

        function Hero(num) as (initial)
            hp = initial

        function damage(num) as (amount)
            hp -= amount
}
```

- **フィールド**はインスタンスごとに値を持ちます。`num hp` は、HP を数として記録するフィールドです。
- **コンストラクタ**はインスタンスを作るときに呼ばれます。オブジェクトと同じ名前で定義します。ここでは引数 `initial` を HP の初期値にします。
- **メソッド**はインスタンスに対して呼び出す関数です。`damage` は、呼び出した相手の HP を `amount` だけ減らします。

この例では `public:` の下にある `hp` と `damage` を外から使えます。オブジェクトの内部だけで使うフィールドやメソッドは `private:` の下に書きます。

## 2人の勇者を作る

```
first = & Hero(100)
second = & Hero(100)

first.damage(30)
print(first.hp)   // 70
print(second.hp)  // 100
```

`Hero(100)` でインスタンスを作り、`&` でそのインスタンスを指すポインタを受け取ります。`&` の前後にはスペースを入れます。

| 表記 | 意味 |
| --- | --- |
| `Hero` | オブジェクトの名前 |
| `Hero(100)` | HP を 100 に初期化したインスタンス |
| `& Hero(100)` | 作ったインスタンスを指すポインタ |
| `*Hero` | そのポインタの型 |

`first` と `second` はそれぞれ別のインスタンスを指します。`first.damage(30)` の中で使う `hp` は `first.hp` です。そのため、`second.hp` は 100 のままです。

## 同じ勇者を指す場合と、コピーを作る場合

今度は HP が 70 になった `first` を使います。

```
ally = first
backup = & objcopy(first)

ally.damage(10)
print(first.hp)   // 60
print(ally.hp)    // 60
print(backup.hp)  // 70
```

`ally = first` でコピーされるのはポインタです。`ally` と `first` は同じ勇者を指すので、どちらから HP を見ても 60 です。

`objcopy(first)` は、その時点のフィールドをコピーして別のインスタンスを作ります。`backup` が指す勇者の HP は 70 のままです。フィールドにポインタが含まれる場合の扱いは、[組み込み関数の「コピー」](../builtins.md#copy)を参照してください。

## 関数に渡す

```
function heal(*Hero, num) as (target, amount)
    target.hp += amount

heal(first, 20)
print(ally.hp)  // 80
```

引数の型に `*Hero` と書くと、勇者へのポインタを受け取れます。`first` にはすでにポインタが入っているので、そのまま渡します。関数の中で `target.hp` を変更すると、同じ勇者を指す `ally` からも回復したことが分かります。

## 継承とオーバーライド

勇者と同じように HP を持ち、受けるダメージが半分になる魔法使いを作ってみましょう。

```
object Mage from Hero {
    public:
        @override
        function damage(num) as (amount)
            super.damage(amount / 2)
}

mage = & Mage(100)
mage.damage(30)
print(mage.hp)  // 85.0
```

`from Hero` で `Hero` の定義を引き継ぎます。これを**継承**と呼びます。ここでは `Mage` にコンストラクタを定義していないので、`Mage(100)` は親のコンストラクタを使って HP を 100 にします。

親から引き継いだメソッドの動作を変更することを**オーバーライド**と呼びます。`@override` を付けた `damage` は、受け取った 30 を半分にして `super.damage` に渡します。`super` で呼び出すのは、同じ魔法使いに対する親の処理です。HP は 15 減って 85 になります。

### 親の型を指定した関数に渡す

```
heal(mage, 10)
print(mage.hp)  // 95.0
```

`mage` の型は `*Mage` です。`Mage` は `Hero` を継承しているため、`*Hero` を受け取る `heal` を魔法使いにも使えます。
