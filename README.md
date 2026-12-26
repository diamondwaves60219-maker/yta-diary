# ytaの一言日記（GitHub Pages版）

一日に一言だけ残す静かな日記。誇り高きサイヤ人の王子プロデュース。

わいこさんの旅ノートのような生成りの紙面・大きな明朝・広い余白に、
深青と金を添えた静的サイト。ビルド不要で、そのまま公開できる。

## ファイル

| ファイル | 役割 |
|---|---|
| `index.html` | ページ本体。SEOメタ・OGP・最新の一言・一覧（静的フォールバック付き） |
| `style.css` | デザイン（生成り・深青・金、ダークモード対応） |
| `entries.json` | 日記データ。ここに1行足すだけで一覧と最新の一言が更新される |
| `robots.txt` | 検索エンジン向け案内 |
| `sitemap.xml` | サイトマップ（公開URL確定後に書き換え） |

## 日記の足し方

`entries.json` の `entries` に1件追加するだけ。

```json
{ "date": "2026-12-27", "text": "今日の一言。" }
```

日付の新しい順に自動で並び、最新の一言も自動で差し替わる。
検索エンジンにも読ませたい場合は、`index.html` の静的な一覧にも同じ行を足すと確実。

## GitHub Pagesで公開する手順

まだ公開していない。公開するときは次の順で進める。

1. GitHubアカウントを用意する（持っていなければ https://github.com/signup で作成）。
2. 新しいリポジトリを作る。名前の例: `yta-diary`
   - アドレスは `https://<ユーザー名>.github.io/yta-diary/` になる。
   - ユーザー名と同じ名前のリポジトリ（`<ユーザー名>.github.io`）にすると
     `https://<ユーザー名>.github.io/` という一番短いアドレスになる。
3. このフォルダの中身（`index.html` など）をリポジトリにアップロードする。
   - ブラウザから: リポジトリの「Add file」→「Upload files」でドラッグ＆ドロップ。
   - コマンドから: `git init` → `git add .` → `git commit` → `git push`。
4. リポジトリの **Settings → Pages** を開き、
   **Source: Deploy from a branch**、Branch: `main` / `(root)` を選んで保存。
5. 数分待つと `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けるようになる。

## 公開後に書き換える場所

公開URLが決まったら、`USERNAME` / `REPO` のプレースホルダを実際のものに置き換える。

- `index.html`: `<link rel="canonical">` と `og:url`
- `robots.txt`: `Sitemap:` の行
- `sitemap.xml`: `<loc>` の行

## 検索（Google / Yahoo）に載せるには

1. 公開後、Google Search Console（https://search.google.com/search-console）に
   サイトを登録し、所有権を確認する。
2. Search Console の「サイトマップ」から `sitemap.xml` を送信する。
3. Yahoo!検索は現在Bingの検索結果を使っているため、Bing Webmaster Tools
   （https://www.bing.com/webmasters）にも登録してサイトマップを送ると確実。
4. 反映には数日〜数週間かかることがある。毎晩の一言を積み重ねるほど載りやすくなる。

## 注意

- これは公開用コピー。Muse内の日記ページ（共有リンク版）とはデータが自動同期しない。
- 毎晩の一言をこちらにも反映するには、`entries.json` への追記と
  GitHubへのpush（またはブラウザでの編集）が必要。
