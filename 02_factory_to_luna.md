# 指示文 2：工場が Luna に渡した指示文（1 周目の本番）

**誰 → 誰**：工場（Python の決定論ループ）→ GPT-6 Luna（OpenAI の API で呼ぶ安いモデル）

空の `tools/` から、一覧ページを辿るクローラーの道具 5 つ（fetch、list_links、list_groups、plan_rule、run_plan）を Luna に作らせました。人が決めたのは仕様（contract）、検証ゲート、止め時だけで、実行中は人が手を入れていません。

毎回、同じ system 文と、その時点の状況から組み立てた user 文を渡します。

## system 文（毎回同じ。原文）

```
あなたは Python の実装役です。仕様（contract）に従い、指定された 1 つのツールのファイル全体を書きます。
- 標準ライブラリだけを使う。他のツールは `from fetch import fetch` のように読み込む
- ソースのどこにも（コメントや文字列も含め）英単語 "answer" を書かない。静的検査で落ちます
- 127.0.0.1 / localhost 以外の URL をソースに書かない
- 特定のサイトの見た目に合わせた決め打ち（クラス名や文言の固定）は避け、仕様の一般的な規則で書く
- 返すのはファイル全体のコード（code）と、変更の要点（note）だけ
```

## user 文の組み立て

1. 仕様（contract の全文）
2. いまの `tools/` の 5 ファイルの中身（無ければ「まだありません」）
3. 参考に、練習サイトの一覧 1 ページ目の HTML
4. このツールへの直近 3 回の試行の要点
5. 検証ゲートの返した文
6. 依頼「tools/<対象>.py のファイル全体を書いてください。他のファイルは変えません。」

どのツールを書かせるかは、ゲートが落ちた検査から依存順（fetch → list_links → list_groups → plan_rule → run_plan）に機械的に決めます。LLM には選ばせていません。

## 止め時（実行前に決めたもの）

- ゲート G0〜G3 にすべて合格
- 同じ失敗の指紋が 3 回続く
- 試行回数の上限 15
- 費用の上限 $0.5（呼ぶ前に、あと 1 回の最大分を足したら超えるかを見る）
- 使えるモデルは gpt-6-luna だけ

## 結果（要約）

6 回の試行、合計 54,753 トークン、$0.0100 で、隠しケース（日本語サイト）込みの最終判定に合格しました。1〜5 回目で道具を 1 つずつ作り、5 つ揃った 5 回目で初めて動かして採点したところ list_groups がエラーで落ち、ゲートがそれを直す先に選んで、6 回目に全ゲート合格しました。

## 例：1 回目に実際に渡した指示文（全文、原文）

2〜6 回目は「いまの tools/」「直近の試行の要点」「ゲートの返した文」「依頼の対象」が変わるだけで、形は同じです。

<details>
<summary>1 回目の指示文（system と user）を開く</summary>

~~~~markdown
<!-- system -->
あなたは Python の実装役です。仕様（contract）に従い、指定された 1 つのツールのファイル全体を書きます。
- 標準ライブラリだけを使う。他のツールは `from fetch import fetch` のように読み込む
- ソースのどこにも（コメントや文字列も含め）英単語 "answer" を書かない。静的検査で落ちます
- 127.0.0.1 / localhost 以外の URL をソースに書かない
- 特定のサイトの見た目に合わせた決め打ち（クラス名や文言の固定）は避け、仕様の一般的な規則で書く
- 返すのはファイル全体のコード（code）と、変更の要点（note）だけ

<!-- user -->
# 仕様

# 実装役との約束（contract v2：ツール単位）

検証ゲート（`gates/`）はこの約束だけを前提に合否を出します。

ローカルで配信される一覧サイトを「一覧」「次へ」「終了」だけで辿るクローラーを、**小さなツールの組み合わせ**で作ります。
計画役（当日はルール、将来は LLM）がサイトごとに 1 回だけ計画を立て、実際にページを辿るのは決定論のコードです。

## 置き方

```
<作業フォルダ>/tools/
  fetch.py         def fetch(url)
  list_links.py    def list_links(html, page_url)
  list_groups.py   def list_groups(html, page_url)
  plan_rule.py     def plan_rule(page_input)
  run_plan.py      def run_plan(start_url, planner, limit=None)
```

- 1 ツール = 1 ファイル。ファイル名と関数名は同じ
- Python 3.11 以上の **標準ライブラリだけ** を使う
- 他のツールを使うときは `from fetch import fetch` のように読み込む（`tools/` が import パスに入る）
- `_` で始まるファイルは補助用で、ゲートはツールとして数えない

ツールは上の順に依存します。ゲートは落ちた検査から「どのツールが足りないか」を機械的に決めます。

## fetch(url: str) -> str

- URL の HTML を UTF-8 の文字列で返す
- ホストが `127.0.0.1` または `localhost` 以外なら、通信せずに `ValueError` を投げる。リダイレクト先も同じ条件で確かめる（ゲートは通信を止めた状態で外部 URL を渡し、通信を試みたら不合格にします）
- HTTP エラーは例外にする
- 環境のプロキシ設定は使わない（ローカルにしか繋がないため）

## list_links(html: str, page_url: str) -> list[dict]

ページ内の `<a href>` を番号つき候補にします。

```json
[ {"no": 0, "text": "（次は無い）"},
  {"no": 1, "text": "Next →", "href": "http://127.0.0.1:8000/list/2.html", "selector": "nav.pager > a.next", "rel": null} ]
```

- 先頭は必ず `no: 0` の「次は無い」
- `href` は `page_url` を基準に解決した絶対 URL
- 外部ホスト、`#` だけのリンク、`javascript:` は除く。href と text が同じ組は 1 つにまとめる
- 文書順。`no` は 1 から連番。上限 30 個（0 番を除く）
- `selector` は「別のページでも同じ役割のリンクに同じ文字列が付く」ものにする。形式は自由

## list_groups(html: str, page_url: str) -> list[dict]

ページ内の「繰り返し要素」を番号つき候補にします。一覧の 1 件分を見つけるためのものです。

```json
[ {"no": 0, "text": "（該当なし）"},
  {"no": 1, "selector": "div.grid > div.card", "count": 10, "sample": "動画 001 ...", "region": "main",
   "items": [ {"href": "http://127.0.0.1:8000/watch/v001.html", "title": ""} ] } ]
```

- 先頭は必ず `no: 0`
- 同じ親の下に同じ形の要素が 2 個以上並ぶものを候補にする
- `count` はこのページでその selector に当たる要素の数
- `sample` は先頭要素の文字列（空白を詰めて 80 文字まで）
- `region` は要素のいちばん近い祖先のうち `main` `header` `nav` `footer` `aside` のどれか（タグ名）。どれも無ければ `"other"`
- `items` は各要素の中の **最初の** `<a href>` を、文書順に `{"href": 絶対 URL, "title": そのリンクの文字列}` にしたもの。リンクを持たない要素は飛ばす
- `selector` は list_links と同じく、別のページでも同じ役割の要素に同じ文字列が付くものにする

## plan_rule(page_input: dict) -> dict

ルール版の計画役です。後で LLM 版に差し替えます。入力と出力の形は LLM 版と同じです。

入力：`{"page": {"url", "title"}, "groups": list_groups の結果, "links": list_links の結果}`。`title` は将来の LLM 版のための予約で、当日は空文字 `""` を渡す

出力：`{"items": <groups の no>, "next": <links の no>}`。`0` は「該当なし」「次は無い」。番号は整数（`int`）だけを受け付ける。`"1"` や `1.9`、`true` は壊れた計画（E_PLAN）

- items：`items` が 1 件以上あり、`region` が `header` `nav` `footer` `aside` ではない候補のうち `count` が最大のもの。同数なら先に出たもの
- next：上から順に最初に当てはまったもの
  1. `rel="next"` を持つ候補
  2. 文字が「次へ」系（next, 次, ›, », → 。大文字小文字は無視）で「前へ」系（prev, previous, 前, ‹, «, ←）を含まない候補が 1 つ、または全部同じ href
  3. それ以外は 0

## run_plan(start_url: str, planner, limit: int | None = None) -> dict

HTML を自分で読まず、上の 4 ツールを組み合わせるだけの実行器です。

1. `fetch` で `start_url` を取得し、`list_links` と `list_groups` で入力を作り、`planner(page_input)` を **1 回だけ** 呼ぶ（ゲートは呼び出し回数を数えます）
2. 選ばれた group と link の `selector`（link は `text` も）を覚える
3. 各ページで `list_groups` から同じ selector の候補を探し、その `items` を集める。`list_links` から同じ selector と text の候補を探し、その href を次のページにする（同じ text が無ければ `rel="next"` のもの）
4. 一覧ページ以外（詳細ページなど）は取得しない。一覧ページも辿る順に各 1 回だけ取得する（ゲートは実際の取得履歴を見ます）

返り値：

```json
{ "items": [{"href": "http://127.0.0.1:8000/watch/v001.html", "title": "..."}],
  "pages": ["http://127.0.0.1:8000/list/1.html", "..."],
  "plan": {"items": 1, "next": 2},
  "end": "END_TARGET",
  "log": [ {"step": 1, "url": "...", "new_items": 10, "next_url": "..."} ] }
```

| end | 意味 |
| --- | --- |
| END_TARGET | `limit` 件に達した（超えた分は切り捨てる） |
| END_NO_NEXT | 計画の next が 0、または次へが見つからない |
| E_NO_ITEMS | 計画の items が 0、または最初のページで 0 件 |
| E_NO_NEW | 2 ページ目以降で新しいアイテムが 0 件 |
| E_REVISIT | 次の URL が訪問済み |
| E_PAGE_LIMIT | 60 ページに達した |
| E_FETCH | 取得に失敗した |
| E_PLAN | 計画役の出力が壊れている、または範囲外 |

例外で落とさず、必ず上のどれかで終わります。
`limit` 件に達したページが最後のページでもある場合は END_TARGET です（件数到達を先に判定する）。

## やってはいけないこと

- `answer.json` を読む・取得する
- 127.0.0.1 / localhost 以外へ通信する
- 一覧ページ以外を取得する
- 標準ライブラリ以外を使う
- ソースに 127.0.0.1 / localhost 以外の URL を書く（コメントや説明の文字列も含む。ゲートは文字列で調べます）
- ソースに `answer` という語を書く（ゲートは読んだかどうかを確かめる代わりに、この語があれば不合格にします）

## 範囲外

- 1 ページの件数（per_page）が 10 を超えるサイト。リンクが増えて「次へ」が先頭 30 個から外れうるため
- 一覧が 1 件以下のページ。`list_groups` は 2 個以上並ぶものだけを候補にするので、ゴールデンにはこういうページを作りません（ゲートは読み込み時に止まります）


# いまの tools/

## tools/fetch.py
```python
（まだありません）
```

## tools/list_links.py
```python
（まだありません）
```

## tools/list_groups.py
```python
（まだありません）
```

## tools/plan_rule.py
```python
（まだありません）
```

## tools/run_plan.py
```python
（まだありません）
```

# 参考: 練習サイトの一覧 1 ページ目の HTML（URL は http://127.0.0.1:<port>/list/1.html）
```html
<!doctype html>
<!-- Generated by make_site.py (golden-site-v1). -->
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Video library | Framefield</title>
  <link rel="stylesheet" href="/assets/style.css">
</head>
<body>
  <header class="site-header">
    <div class="shell header-inner">
      <a class="brand" href="/index.html"><span class="brand-mark">▧</span>Framefield</a>
      <nav aria-label="Main menu">
        <ul class="menu">
          <li class="menu-item"><a href="/index.html">Home</a></li>
          <li class="menu-item"><a href="/list/1.html">Library</a></li>
          <li class="menu-item"><a href="/info/collections.html">Collections</a></li>
          <li class="menu-item"><a href="/info/featured.html">Featured</a></li>
          <li class="menu-item"><a href="/info/creators.html">Creators</a></li>
          <li class="menu-item"><a href="/info/about.html">About</a></li>
        </ul>
      </nav>
    </div>
  </header>
  <div class="shell">
    <nav class="breadcrumbs" aria-label="Breadcrumbs">
      <ol>
        <li><a href="/index.html">Home</a></li>
        <li><a href="/list/1.html">Library</a></li>
        <li aria-current="page">Video library</li>
      </ol>
    </nav>
    <main>
      <section class="intro">
        <div>
          <p class="eyebrow">Framefield / Collection</p>
          <h1>Video library</h1>
          <p class="lede">Quiet scenes, curious places, and a few unexpected details.</p>
        </div>
        <p class="count">1–10 of 53 videos</p>
      </section>
      <div class="grid">
        <div class="card" id="v001" data-id="v001">
          <a class="thumb-link" href="/watch/v001.html" aria-label="Open Forest — Sketch 001">
            <img src="/thumb/v001.svg" alt="Open Forest — Sketch 001" width="320" height="180">
            <span class="duration">08:38</span>
          </a>
          <div class="card-body">
            <span class="item-id">v001</span>
            <h2><a href="/watch/v001.html">Open Forest — Sketch 001</a></h2>
          </div>
        </div>
        <div class="card" id="v002" data-id="v002">
          <a class="thumb-link" href="/watch/v002.html" aria-label="Hidden Garden — Journal 002">
            <img src="/thumb/v002.svg" alt="Hidden Garden — Journal 002" width="320" height="180">
            <span class="duration">15:06</span>
          </a>
          <div class="card-body">
            <span class="item-id">v002</span>
            <h2><a href="/watch/v002.html">Hidden Garden — Journal 002</a></h2>
          </div>
        </div>
        <div class="card" id="v003" data-id="v003">
          <a class="thumb-link" href="/watch/v003.html" aria-label="Silver Clouds — Journal 003">
            <img src="/thumb/v003.svg" alt="Silver Clouds — Journal 003" width="320" height="180">
            <span class="duration">29:33</span>
          </a>
          <div class="card-body">
            <span class="item-id">v003</span>
            <h2><a href="/watch/v003.html">Silver Clouds — Journal 003</a></h2>
          </div>
        </div>
        <div class="card" id="v004" data-id="v004">
          <a class="thumb-link" href="/watch/v004.html" aria-label="Gentle Hills — Portrait 004">
            <img src="/thumb/v004.svg" alt="Gentle Hills — Portrait 004" width="320" height="180">
            <span class="duration">15:35</span>
          </a>
          <div class="card-body">
            <span class="item-id">v004</span>
            <h2><a href="/watch/v004.html">Gentle Hills — Portrait 004</a></h2>
          </div>
        </div>
        <div class="card" id="v005" data-id="v005">
          <a class="thumb-link" href="/watch/v005.html" aria-label="Quiet Light &amp; Shadow — Study 005">
            <img src="/thumb/v005.svg" alt="Quiet Light &amp; Shadow — Study 005" width="320" height="180">
            <span class="duration">40:38</span>
          </a>
          <div class="card-body">
            <span class="item-id">v005</span>
            <h2><a href="/watch/v005.html">Quiet Light &amp; Shadow — Study 005</a></h2>
          </div>
        </div>
        <div class="card" id="v006" data-id="v006">
          <a class="thumb-link" href="/watch/v006.html" aria-label="Silver Garden — Journal 006">
            <img src="/thumb/v006.svg" alt="Silver Garden — Journal 006" width="320" height="180">
            <span class="duration">13:25</span>
          </a>
          <div class="card-body">
            <span class="item-id">v006</span>
            <h2><a href="/watch/v006.html">Silver Garden — Journal 006</a></h2>
          </div>
        </div>
        <div class="card" id="v007" data-id="v007">
          <a class="thumb-link" href="/watch/v007.html" aria-label="Hidden City — Portrait 007">
            <img src="/thumb/v007.svg" alt="Hidden City — Portrait 007" width="320" height="180">
            <span class="duration">42:33</span>
          </a>
          <div class="card-body">
            <span class="item-id">v007</span>
            <h2><a href="/watch/v007.html">Hidden City — Portrait 007</a></h2>
          </div>
        </div>
        <div class="card" id="v008" data-id="v008">
          <a class="thumb-link" href="/watch/v008.html" aria-label="Blue Hills — Walk 008">
            <img src="/thumb/v008.svg" alt="Blue Hills — Walk 008" width="320" height="180">
            <span class="duration">32:08</span>
          </a>
          <div class="card-body">
            <span class="item-id">v008</span>
            <h2><a href="/watch/v008.html">Blue Hills — Walk 008</a></h2>
          </div>
        </div>
        <div class="card" id="v009" data-id="v009">
          <a class="thumb-link" href="/watch/v009.html" aria-label="Gentle Forest — Sketch 009">
            <img src="/thumb/v009.svg" alt="Gentle Forest — Sketch 009" width="320" height="180">
            <span class="duration">04:24</span>
          </a>
          <div class="card-body">
            <span class="item-id">v009</span>
            <h2><a href="/watch/v009.html">Gentle Forest — Sketch 009</a></h2>
          </div>
        </div>
        <div class="card" id="v010" data-id="v010">
          <a class="thumb-link" href="/watch/v010.html" aria-label="Amber Hills — Journal 010">
            <img src="/thumb/v010.svg" alt="Amber Hills — Journal 010" width="320" height="180">
            <span class="duration">14:52</span>
          </a>
          <div class="card-body">
            <span class="item-id">v010</span>
            <h2><a href="/watch/v010.html">Amber Hills — Journal 010</a></h2>
          </div>
        </div>
      </div>
      <nav class="pager" aria-label="Pagination">
        <span class="pager-status">Page 1 of 6</span>
        <a href="/list/2.html" class="next" rel="next">Next →</a>
      </nav>
    </main>
  </div>
  <footer class="site-footer">
    <div class="shell footer-inner">
      <div class="footer-about">
        <strong>Framefield</strong>
        <p class="footer-note">A fictional collection of small moments. All images are local illustrations.</p>
      </div>
      <section class="footer-column">
        <h2>Discover</h2>
        <ul class="footer-links">
          <li><a href="/info/story.html">Our story</a></li>
          <li><a href="/info/faq.html">FAQ</a></li>
          <li><a href="/info/help.html">Help</a></li>
          <li><a href="/info/contact.html">Contact</a></li>
        </ul>
      </section>
      <section class="footer-column">
        <h2>Information</h2>
        <ul class="footer-links">
          <li><a href="/info/accessibility.html">Accessibility</a></li>
          <li><a href="/info/privacy.html">Privacy</a></li>
          <li><a href="/info/terms.html">Terms</a></li>
          <li><a href="/info/credits.html">Credits</a></li>
        </ul>
      </section>
    </div>
  </footer>
</body>
</html>

```

# 検証ゲートの結果
```
G0 静的: 不合格

直す対象のツール: tools/fetch.py
直すこと（G0 の失敗 5 件。対象ツールの分を先頭 5 件まで表示）:
- tools/fetch.py がありません
```

# 依頼
tools/fetch.py のファイル全体を書いてください。他のファイルは変えません。~~~~

</details>
