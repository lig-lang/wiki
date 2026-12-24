# データ処理（data.lig）

| 関数 | 内容 |
|---|---|
| `shuffle(values, seedvalue)` | シード値を指定し, 要素の順序を入れ替えた新しいベクトルへのポインタを返します. |
| `parsecsv(source)` | CSV形式の文字列を読み取ります. |
| `readcsv(path)` | CSVファイルを読み取ります. |

CSVの読み取りに成功した場合は`"value"`に行ごとのベクトルへのポインタが, 失敗した場合は`"reason"`に理由が入ります. CSV の各セルは文字列です. `"ok"` は bool 型です.

## 使用例

```
import "data.lig"

result = parsecsv("name,score\nA,80")
if result["ok"]
    rows = result["value"]
    print(rows[1][0])  //A
else
    warn(result["reason"])
```

## ソース

[data.lig のソース](https://raw.githubusercontent.com/lig-lang/lig/main/stdlib/data.lig)をコピーし, `data.lig`として保存します.
