# 端末のUI（ui.lig）

コマンドプロンプトなどの端末で, 項目の選択やファイルの指定ができるようにします.

| 関数 | 内容 |
|---|---|
| `menu(title, items)` | 項目を縦に並べ, 選ばれた位置を返します. |
| `askfile(label)` | ファイルのパスを入力してもらいます. |
| `progress(label, done, total)` | 進み具合を同じ行に表示します. |

画面全体は消さず, 呼び出した順に上から表示します. 文の表示には`print`, 入力欄には`input`を使用します.

## 使用例

```lig
import "ui.lig"

choice = menu("画像ツール", & ["変換する", "終了"])
if choice == 0
    file = askfile("ファイル")
    if file["ok"]
        for i in [1 .. 100]
            //ここで少しずつ処理する
            progress("処理中", i, 100)
        print("完了しました")
```

```text
画像ツール
> 変換する
  終了
ファイル > photo.txt
処理中 [####################] 100%
完了しました
```

## menu

↑↓キーで項目を選び, Enterキーで決定します. 戻り値は選んだ項目の位置で, 0から始まります. Escキーを押した場合は-1を返します.

- 項目は文字列のベクトルで指定します. 空のベクトルはErrorになります.
- 端末の幅を超える項目は, 端で切れて表示されます.
- 項目の数は, 画面の高さに収まるようにします.

## askfile

パスを入力するか, 端末にファイルをドラッグしてEnterキーを押します. ファイルが見つからない場合は, もう一度入力を求めます.

`"ok"`が`true`の場合は, `"value"`にパスが入ります. 何も入力せずにEnterキーを押した場合は, `"ok"`が`false`, `"reason"`が`"cancelled"`になります.

戻り値はポインタなので, `&`を付けずに`file = askfile("ファイル")`と書きます.

## progress

`done`は0以上`total`以下の数です. `done`が`total`と等しくなると改行します. `total`が0の場合はErrorになります.

## ソース

[ui.lig のソース](https://raw.githubusercontent.com/lig-lang/lig/main/stdlib/ui.lig)をコピーし, `ui.lig`として保存します.
