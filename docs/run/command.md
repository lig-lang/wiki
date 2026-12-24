# 実行コマンド

| コマンド | 動作 |
|---|---|
| `lig main.lig` | main.ligを直接実行します. |
| `lig main.lig --run` | コンパイルして実行します. |
| `lig main.lig --compile` | コンパイルしてmain.exeを作成します. |
| `lig --version` | インストールしたLIGのバージョンを表示します. |

`--run`と`--compile`を使用する場合はCコンパイラが必要です.

次のリリースからは, `--compile`で作成するmain.exeがすでにある場合, 新しいものに置き換えます. コンパイルに失敗したときは前のmain.exeを残します.
v0.7ではErrorとなるため, 前のmain.exeを削除してからコンパイルします.

## プログラムに引数を渡す

main.lig
```lig
a = & args()
print(a[0])
```

```
lig main.lig hello
```

ファイル名の後に続けた値は, 文字列として`args`で受け取れます. 上の例では`hello`を出力します.
`--run`を使用する場合は`lig main.lig --run hello`のように, `--run`の後に記述します.
