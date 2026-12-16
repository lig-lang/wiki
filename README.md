# LIG Wiki

Official documentation for the LIG programming language.

## 編集方法

`docs/` に Markdown ファイルを追加し、`docs/SUMMARY.md` の目次にリンクを追加します。トップページは `docs/README.md` です。

## ローカルでの確認

Node.js 24 を使用します。

```sh
npm install
npm run dev
```

`npm run build` で `_book/` に静的サイトを生成します。
