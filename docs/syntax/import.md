# インポート

## export

calc.lig
```lig
export function diff(num, num) as (x, y)
    return x - y
```

他のファイルから使用する定義の先頭に`export`を付けます.
変数, 関数, オブジェクト, 演算子, 比較演算子に使用できます.

## import

main.lig
```lig
import "calc.lig"

print(diff(7, 2))  //5
```

`import`に続けてファイルのパスを文字列で指定します.
読み込んだファイルで`export`された名前をそのまま使用できます.

相対パスの基準は, `import`を記述したファイルのあるディレクトリです.

## 複数のファイルの読み込み

```lig
import "calc.lig", "lib/units.lig"
```

以下のように分けて記述することもできます.

```lig
import "calc.lig"
import "lib/units.lig"
```

`import`はファイルの先頭にまとめて記述します.

同じファイルを複数回指定した場合, 読み込みは1回だけ行われます.
異なるファイルから同じ名前をインポートすることはできません.
また, ファイル同士が直接または間接的に互いを読み込むことはできません.
