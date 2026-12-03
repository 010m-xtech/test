# 速達生ビール ストーリー（店舗カスタマイズ版）

`config.js` の書き換えと `assets/` の画像追加・差し替えだけで、別店舗用に変更できます。

## 新しい店舗用を作る（GitHub）
1. このリポジトリを「Use this template」→「Create a new repository」で複製（店舗ごとに1つ）
2. GitHub上で `config.js` を開き、鉛筆アイコンで編集 → Commit changes
3. `assets/` を開き「Add file → Upload files」で画像を追加（同じ名前でアップすると差し替え）
4. 初回のみ：Settings → Pages → Branch を `main` / `(root)` にして Save
5. 数分後、`https://（アカウント名）.github.io/（リポジトリ名）/` で公開されます（QRコード化してご利用ください）

## 差し替え早見表
| 変更したい内容 | 場所 |
|---|---|
| ビール画像（トップ・感想画面） | `assets/beer.webp` を差し替え、または `beerImage` にパス指定 |
| 店名・到着の文言 | `name` |
| 「◯日以内」・注釈 | `days` / `note` |
| メーカー名（◯◯ビール工場） | `maker` |
| 市名・名所イラスト | `city` / `landmarkImage`（`assets/landmark/` に置く） |
| 看板の文字・ロゴ | `signTop` `signMain` / `signLogo`（`assets/shop/` に置く） |
| 経由倉庫の名前・ロゴ | `warehouse` |
| ラッキーメニュー名・写真 | `menus`（写真は `assets/menu/` に置く） |

## 画像のコツ
- ビール・名所イラストは背景透過のPNG/WebPがきれいに載ります（名所は横長〜正方形、約800px幅で十分）
- メニュー写真は横長（16:10）がぴったり。1枚500KB以下推奨
- ファイル名は半角英数字（例：`komaki.png`）
