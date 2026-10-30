# eth-reports

Ethereum の日次マーケットレポートと、アップデートなど固有の材料の解説記事。GitHub Pages（Jekyll）で公開する。

- `reports/YYYY-MM-DD/index.html` — その日のレポート（完成品の HTML。Jekyll は変換しない）
- `_data/reports.json` — レポート一覧の元データ（日付・タイトル・要約。新しい順）
- `_articles/<slug>.md` — 解説記事（`/articles/<slug>/` になる）
- `index.html` / `reports/index.html` / `articles/index.html` — トップと一覧
