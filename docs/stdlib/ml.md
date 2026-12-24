# 機械学習・行列演算（ml.lig）

| 関数 | 内容 |
|---|---|
| `matmat(a, b)` | 行列同士の積 |
| `mean(v)` | 平均 |
| `argmax(v)` | 最大値が最初に現れる位置 |
| `sigmoid(x)`, `softmax(scores)` | シグモイド関数, ソフトマックス関数 |
| `binaryentropy(p)` | 確率pの二値エントロピー |
| `crossentropy(scores, label)` | スコアと正解の要素番号から求めた交差エントロピー |

`matmat` は成功時に `result["ok"]` が true, `result["value"]` が積へのポインタとなります. 次元の不一致などでは理由を `result["reason"]` に返します.

## 使用例

```
import "ml.lig"

scores = & [10, 30, 20]
print(argmax(scores))  //1
```

## ソース

[ml.lig のソース](https://raw.githubusercontent.com/lig-lang/lig/main/stdlib/ml.lig)をコピーし, `ml.lig`として保存します.
