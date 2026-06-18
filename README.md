# シゴトモ診断

生年月日から、あなたを表す“仕事の相棒（シゴトモ）”12タイプを診断する1枚完結のHTMLアプリです。
診断結果からLINE公式アカウントへの登録導線、X／LINE／リンクコピーでのシェア機能を備えています。

## 公開URL

https://tarokuma555-maker.github.io/shigotomo-shindan/

## 構成

- `index.html` — アプリ本体（HTML / CSS / JS すべて内包・依存ライブラリなし）

## 公開前に設定する項目

`index.html` 内の `<script>` 冒頭にある設定を書き換えてください。

| 変数 | 内容 |
| --- | --- |
| `LINE_URL` | あなたのLINE公式アカウントの友だち追加URL（例: `https://lin.ee/xxxxx`）|
| `SHARE_URL` | 診断ページの公開URL（設定済み）|

OGP画像を表示したい場合は、`ogp.png` をリポジトリ直下に置き、`<head>` 内の `og:image` のコメントを外してください。
