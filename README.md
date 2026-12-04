# lala-column-preview

LaLa Beauty Clinic「アートメイクコラム」の公開前プレビュー（社内確認用・noindex）。

- 本番（https://lalabeautyclinic.jp/artmake/column/）の現在の状態に、未公開の記事を追加した表示
- URL構成は本番と同じ: 一覧 `artmake/column/`、カテゴリー `artmake/column/category/<slug>/`、記事 `artmake/column/<slug>/`
- ヘッダー・フッター・CSS/JS は本番のものを読み込む。一覧・記事の本文部分はテーマのテンプレートと同じマークアップで生成
- `artmake/` 配下の5ページは本番ページの複製（下部のコラム導線に未公開記事を含めて表示）
- 計測タグ（GTM）は外してあり、閲覧しても本番のアクセス解析には記録されない
- 生成元: `build_column_stage.py` + `コラム/articles/*.md`（旧 `/column/` 構成は 2026-12-04 に廃止、旧URLは新一覧へ転送）
- 検索エンジンには登録されません（noindex / robots.txt）
