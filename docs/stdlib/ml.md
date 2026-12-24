# 機械学習・行列演算（ml.lig）

| 関数 | 内容 |
|---|---|
| `matmat(a, b)` | 行列同士の積 |
| `mean(v)` | 平均 |
| `vsum(v)` | 旧コード向けの合計（新しいコードでは組み込みの `sum(v)` を使用） |
| `argmax(v)` | 最大値が最初に現れる位置 |
| `sigmoid(x)`, `softmax(scores)` | シグモイド関数, ソフトマックス関数 |
| `binaryentropy(p)` | 確率pの二値エントロピー |
| `crossentropy(scores, label)` | スコアと正解の要素番号から求めた交差エントロピー |

`exp`, `log`, `dot`, `matvec` は[組み込み関数](../builtins.md#math)なので, インポートは不要です.
`matvec` の結果は新しいベクトルの実体です. 変数への代入には `result = & matvec(m, v)` と書きます.

`matmat` は成功時に `result["ok"]` が true, `result["value"]` が積へのポインタとなります. 次元の不一致などでは理由を `result["reason"]` に返します.

**v0.6 を使っている場合:** 新しい組み込み名には未対応のため, [v0.6 用 ml.lig](https://raw.githubusercontent.com/lig-lang/lig/v0.6/stdlib/ml.lig) を使用してください. 下記は組み込み名変更後の処理系用です.

## 使用例

```
import "ml.lig"

scores = & [10, 30, 20]
print(argmax(scores))  //1
```

## ソース

以下をコピーし, `ml.lig`として保存します. [テキストで開く](https://raw.githubusercontent.com/lig-lang/lig/main/stdlib/ml.lig)

```text
export function sigmoid(num) as (x)
    if x >= 0
        return 1 / (1 + exp(- x))
    e = exp(x)
    return e / (1 + e)

export function binaryentropy(num) as (p)
    if p == 0 or p == 1
        return 0.0
    q = 1 - p
    return -(p * log(p) + q * log(q))

export function vsum(*vec) as (values)
    return sum(values)

export function mean(*vec) as (values)
    return sum(values) / count(values)

export function argmax(*vec) as (values)
    best = 0
    largest = values[0]
    for i in [1 .. count(values) - 1]
        if values[i] > largest
            best = i
            largest = values[i]
    return best

function shiftedexp(num, num) as (score, peak)
    // Values this far below the peak round to zero even if subtraction overflows.
    if score / 2 - peak / 2 < -400
        return 0.0
    return exp(score - peak)

export function softmax(*vec) as (scores)
    peak = max(scores)
    weights = & [0 .. count(scores) - 1]
    normalizer = 0.0
    for i in [0 .. count(scores) - 1]
        weight = shiftedexp(scores[i], peak)
        weights[i] = weight
        normalizer += weight
    for i in [0 .. count(weights) - 1]
        weights[i] = weights[i] / normalizer
    return weights

export function crossentropy(*vec, num) as (scores, label)
    correct = scores[label]
    peak = max(scores)
    normalizer = 0.0
    for score in scores
        normalizer += shiftedexp(score, peak)
    // Subtract like-signed integers before converting, to retain small gaps.
    if (peak >= 0 and correct >= 0) or (peak < 0 and correct < 0)
        gap = peak - correct
    else
        gap = (peak + 0.0) - correct
    return gap + log(normalizer)

export function matmat(*vec, *vec) as (left, right)
    if count(left) == 0 or count(right) == 0
        return & ["ok": false, "reason": "matmat requires nonempty matrices"]
    inner = count(right)
    width = count(right[0])
    for row in left
        if count(row) != inner
            return & ["ok": false, "reason": "matmat dimension mismatch"]
    for row in right
        if count(row) != width
            return & ["ok": false, "reason": "matmat requires rectangular matrices"]
    columns = & [0 .. width - 1]
    for j in [0 .. width - 1]
        column = & [0 .. inner - 1]
        for k in [0 .. inner - 1]
            column[k] = right[k][j]
        columns[j] = column
    result = & [0 .. count(left) - 1]
    for i in [0 .. count(left) - 1]
        if width == 0
            result[i] = & []
        else
            result[i] = & matvec(columns, left[i])
    return & ["ok": true, "value": result]
```
