# 株式会社O-kun 旧サイト（公開終了）

このリポジトリは、株式会社O-kun の旧サイト（https://ohkun1121-del.github.io/website/）の公開元だった。

- 2026-11-29 に公開を終了した。公開していたページ（`index.html`）はこのリポジトリから削除した。以前の内容は Git の履歴に残っている
- 公式サイトは https://ohkun1121-del.github.io/ohkun/ （公開元は `ohkun1121-del/ohkun`）
- `.nojekyll` は、この README がサイトのトップとして表示されないようにするために置いている

## 公開を完全に止める手順（GitHub の設定）

ファイルを消すだけでは、GitHub Pages の設定は残る。`ohkun1121-del` のアカウントで次を行う。

1. GitHub で `ohkun1121-del/website` を開き、Settings → Pages を開く
2. 「Your site is live at」の横の「…」メニューから「Unpublish site」を選ぶ（出典: GitHub Docs「Unpublishing a GitHub Pages site」 https://docs.github.com/en/pages/getting-started-with-github-pages/unpublishing-a-github-pages-site ）。公開をやめるだけで、リポジトリの中身や設定は消えない
3. 必要なら Settings → General の一番下で「Archive this repository」を押し、読み取り専用にする

公開を止めた後、旧 URL は 404 になり、検索結果からは数週間で消える。急いで消したい場合は、Google Search Console に旧 URL のプロパティがあれば「削除」ツールで一時的に非表示にできる。
