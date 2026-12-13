# CLAUDE.md

埼玉県芸術文化振興財団の公演情報を Atom フィードとして配信する GitHub Pages。

**このリポジトリは配信先の Pages だけを持つ。** フィードを生成するコード・テンプレート・テスト・依存はすべて [hanwarai/rss](https://github.com/hanwarai/rss) の `sites/saitama_culture/` にある。購読 URL を変えずに生成側を 1 リポジトリへ集約するための構成。

**ローカルのクローンだけフォルダ名に `-rss` が付いていない**（`/Users/hanwarai/repo/saitama-culture`）。リポジトリ名は `saitama-culture-rss`。

出力 URL: `https://hanwarai.github.io/saitama-culture-rss/feed.xml`

## 単一フィード型

`feed.xml` だけを出し、index は作らない。`feed.csv` も無い（公演一覧を API から丸ごと取るため）。

**seed しない。** 公演 0 件なら `RuntimeError` で run ごと落ち、`upload-pages-artifact` に到達しないので前回のデプロイが残る（旧実装はこの場合に空のフィードを書いていた）。

## ワークフロー

**`publish-from-monorepo.yaml`** — 配信。main への push、1 日 1 回（00:00 UTC）の schedule、`workflow_dispatch` で起動する。

`hanwarai/rss` を checkout（自リポジトリは checkout しない）→ `uv run python -m sites.saitama_culture` → `sites/saitama_culture/feeds/` を Pages にデプロイ。

- `hanwarai/rss` は public なので既定の `GITHUB_TOKEN` で checkout できる。**PAT は不要**
- 読む `resolve-uv-version.sh` も rss 側。checkout でワークスペースが rss の内容に置き換わるため
- scheduled run の失敗は `notify-failure` が `ci-failure` ラベルの Issue に起票する
- `SSL_VERIFY` は `rsskit.create_session()` が読む。workflow で渡す必要はない

**`ci.yaml`** — PR ゲート。actionlint と、二重波括弧が一重に潰れた式を弾く guard だけを回す。**ジョブ名 `quality` を変えると branch protection の必須チェックが報告されず、PR が永久に pending になる**（兄弟リポジトリは `check` だが、ここだけ `quality`）。

**`dependabot-auto-merge.yaml`** — non-major の Dependabot PR に auto-merge を有効化する。`certifi` / `tzdata` は日付バージョニングで年をまたぐ更新が major に分類されるため例外。

## Gotchas

- **`dependabot-auto-merge.yaml` を `pull_request_target` に戻さない。** GitHub が public リポジトリでの `pull_request_target` を既定で禁止する event policy を入れ、2026-12-02 から強制している。戻すと `startup_failure` になり 1 ステップも走らない
- **`hanwarai/rss` への push ではこのワークフローは起動しない**。GitHub は他リポジトリの push をイベントにしないため、生成コードの修正が配信に出るのは最大 24 時間後の schedule 実行か手動 dispatch
- **`GITHUB_TOKEN` 名義でマージされたコミットも起動しない**。`github-actions[bot]` が起こしたイベントは新しい run を作らないという GitHub の仕様。人間のトークンでマージした場合は通常どおり起動する
- **`uses:` の行は各ワークフローファイルに重複させたまま**にする。dependabot の github-actions エコシステムは `.github/workflows/` とルートの `action.yml` しか走査しないため、composite action へ切り出すとバージョン追跡から外れる（dependabot-core#9788）
- `publish-from-monorepo.yaml` を変更する PR は、その変更が動くかを PR 上で検証できない。マージ後に `workflow_dispatch` で 1 回回して確認する
- 旧実装の出力先は `dist/feed.xml` だった。新経路は rss 側の `sites/saitama_culture/feeds/` を使うので `dist/` は追跡しない
