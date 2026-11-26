# 指示文 1：ゴールデンファイル（練習サイトと正解データ）の作成

**誰 → 誰**：なお → ChatGPT

練習用の一覧サイトと、その正解データ（answer.json）を作る生成スクリプト `make_site.py` を書かせた指示文です。

> **注記**：下の文面は、事前の準備書に「ChatGPT に渡す用」として書いた版です。実際に ChatGPT に送った文面は残っていないため、送った文と一字一句同じかは確かめていません。

## 指示文

```markdown
Python 標準ライブラリだけで make_site.py を書いてください。

使い方:
  python make_site.py --seed 1 --items 53 --per-page 10 --variant basic --out out/basic

出力:
  out/basic/site/    配信する静的 HTML（python -m http.server --bind 127.0.0.1 -d out/basic/site）
  out/basic/answer.json   正解（site/ の外に置く。配信しない）

サイトの中身:
- 架空の動画（または画像）の一覧。カード型のグリッドで並べる
- 各カードは固有 ID、題名、サムネイル画像、再生時間、詳細ページへのリンクを持つ
- カードの中には「サムネイルを囲むリンク」と「題名のリンク」があり、どちらも同じ詳細ページを指す。カード内の最初の <a href> が詳細ページ
- サムネイルは小さな SVG ファイルを生成して置く（外部の画像は使わない）
- 同じ seed なら毎回バイト単位で同じ出力
- 各一覧ページに、ヘッダーのメニュー、パンくず、フッターなど「次へ」以外のリンクを 10 個以上
- 一覧以外の繰り返し要素（メニューの項目、フッターのリンク列など）も 2 種類以上
- 総件数は 1 ページの件数の倍数にしなくてよい（53 件なら最終ページは 3 件）
- ページ送りは通常のリンクだけ。「もっと見る」ボタンや無限スクロール、JavaScript での描画は使わない

変種 (--variant):
- basic: 「Next →」と「← Previous」。href は絶対パス
- ja: 「次へ」「前へ」。href は相対パス
- single: 7 件・1 ページ、次へ無し（--items 7 を指定したときの形と同じでよい）

answer.json の形:
{
  "seed": 1, "variant": "basic", "items_total": 53, "per_page": 10,
  "start_url": "/list/1.html",
  "item_selector": "div.grid > div.card",
  "next_selector": "nav.pager > a.next",
  "pages": [
    { "url": "/list/1.html", "next_url": "/list/2.html", "item_ids": ["v001", "..."] },
    { "url": "/list/6.html", "next_url": null, "item_ids": ["v051", "v052", "v053"] }
  ],
  "items": [ { "id": "v001", "title": "...", "href": "/watch/v001.html", "thumb": "/thumb/v001.svg", "duration": "12:34" } ]
}
next_url は絶対パスに解決した値。最終ページは null。
サイトと answer.json は同じデータから作ること。
```

## この指示の狙い（後から書き足した説明）

- 正解ファイルを配信フォルダの外に置くのは、AI が `/answer.json` を取りに行けば正解が読めてしまうからです。抜け道は使われる前提で塞ぎました。
- 日本語版（ja）は、工場のループには見せない隠しケースにして、最後に 1 回だけ判定に使いました。

## 結果（要約）

ChatGPT は 1 回で生成スクリプトとテストを返しました。ゲートに通したところ、「件数が最大の繰り返し」を一覧とみなす規則が、件数の少ないサイトでフッターのリンク列を一覧と誤認する問題が見つかり、仕様に「その要素がヘッダーやフッターの中か」を足して直しました。
