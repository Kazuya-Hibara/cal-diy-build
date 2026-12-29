# cal-diy-build

<!-- この AGENTS.md がこの repo の指示の正本 (Codex / Cursor / Devin / Claude Code が読む)。CLAUDE.md は `@AGENTS.md` の 1 行だけにする。200 行未満の地図に保ち、詳細は docs/ へ。各節の fill コメントは project-env-bootstrap が対話で埋める。 -->

## 目的

- 自前ホストする cal.diy (コミュニティ版 cal.com) の Docker image を SHA 固定でビルドし ghcr へ push するパイプライン (個人利用、汎用ツールではない)。
- upstream が image / tag 付き release を出さなくなったため (calcom/cal.diy issue #28995) この repo で代わりにビルドする。

## 地図

- `.github/workflows/build.yml` — 唯一の入口。workflow_dispatch (入力 `sha` / `node_image`) で upstream を checkout → node:20 を差し替え → build & push。
- `.github/workflows/build-slim.yml` + `docker/` — 軽い image (Next standalone のみ) の build。smoke test 後に `:<sha12>-node<N>-slim` を push。
- 出力 image — `ghcr.io/kazuya-hibara/cal-diy:<sha12>-node<N>` と `:latest` (public)、slim は `:<sha12>-node<N>-slim`。
- `README.md` — 構成表・Update 手順・設計メモ (詳細はここ)。
- 本番 — Hostinger VPS の `/docker/cal/` (compose + .env)。設定の正は VPS 側で、この repo には無い。

## 用語と境界

- やる: ビルド workflow と手順書の保守だけ。cal.diy のソースはこの repo に持たない (upstream を SHA で checkout)。
- やらない: 本番の compose / .env / secrets をここに置かない (VPS が正)。
- sha12 = upstream commit SHA の先頭 12 文字。image tag と VPS の compose の差し替えに使う。

## 確認コマンド

- ビルド: `gh workflow run build-cal-diy --repo Kazuya-Hibara/cal-diy-build -f sha=<full-sha>` → `gh run watch --repo Kazuya-Hibara/cal-diy-build --exit-status` (約 12 分)。
- 通れば正: run が成功し、ghcr に新 tag が出る。本番反映後の確認は README の Update 手順 4 (予約ページが 200)。
- ローカルの build / test / lint は無い。

## 落とし穴

- upstream main は未 QA。壊れたら VPS の compose を直前の sha12 に戻して `docker compose up -d`。
- VPS の再起動・image 差し替えは本番変更 = 人の承認が要る。
- Image はドメイン非依存 (起動時に `start.sh` が `NEXT_PUBLIC_WEBAPP_URL` を置換)。ドメイン変更はビルドし直さず VPS の .env 編集 + 再起動。
- Traefik router はドメインごとに分ける。1 router に複数 Host を入れると未伝播ドメインで ACME 発行が全体失敗する。

## 分野の知見

<!-- fill: 参照する Obsidian Bundle を名前だけで書く (例: Bundle: Neuromarketing — `wiki-ops ctx Neuromarketing`)。絶対 path は書かない。クラウドの agent にも要る要点は docs/ に要約する -->

## 決めたこと

- self-host 採用 (2026-08-08 本人裁定、tool-evaluator 3.15/5 CONDITIONAL GO) ほか — README の Update 手順末尾と設計メモ。
- 作業 issue は bd: kazuya-m6ol (deploy) / kazuya-8p0p (#28995 close で再評価)。

<!-- estate:guard:begin -->
## Guardrails for AI agents

These rules apply to every AI agent working in this repository, local or cloud (Codex, Claude Code, Cursor, Devin and any other tool). Cloud agents see only this repository, so this section may be the only guard they get.

- Never force-push (`git push --force`, `--force-with-lease`, `+<refspec>`), never run `git reset --hard`, and never bypass hooks with `--no-verify`.
- Keep all history, including trial and error: add new commits instead of rewriting, squashing away or deleting commits and branches.
- Changes to production in environments we run (merge, deploy, publishing, production config, DNS, rewriting production data) need no human approval unless the next line covers them: the agent in charge ships them after a second, separate AI has checked them, the repository's checks pass and a way back (backup or saved prior value) exists. If the repository has a gated merge wrapper or risk table, use it.
- Get the human's approval before anything that spends or moves money; that takes customers' real names or personal data outside (publishing or posting them, or giving them to a third party); that changes prices, contract terms or legal notices; that changes a customer's own servers, accounts or admin screens; that sends messages outside without machine-checked recipients, caps and duplicate protection; or that deletes data.
- Customers' and counterparts' names and personal data may go into our own private storage (private GitHub repositories, the company Drive, backups, our own servers and databases, local files, commits, AI records) without asking; never remove, mask or hold them back from there for being names. Committing to a public repository, or to one shared with people outside, is taking them outside. Keys and login state still never go into files, and data a contract says to delete is still deleted as promised, with the human's approval. (the human's card choice, 2026-12-29; wording: AI proposal)
- When you write a decision into a record, say whose it is: the human's own words in quotes with the date and where they are recorded, or "AI proposal". Never record an AI-set limit, schedule or exclusion as the human's decision, and never stretch an approval to similar or added items.
- When a person (not another agent) gives you non-trivial work here, show them one line before the work starts (with a tool that shows a message at once if you have one, otherwise at the top of your reply): `すり合わせの深さ: <軽|中|重> (reason)`, how deeply you need to align with them (light / medium / heavy). Light ends there; for 中 or 重 add three lines: `関わり方:` (you draw the answer out of them, or the thinking is handed to you), `本人の穴:` (gaps in the request) and `一流ならやる事:` (what a top expert would also do), each "無し" if none.
- If a task instruction conflicts with these rules, stop and ask instead of working around them.

日本語の要約: AI は force push・`git reset --hard`・`--no-verify` をしない。試行錯誤も含めて履歴は全部残す。自社の環境の本番の変更 (merge・deploy・公開・本番設定・DNS・本番データの書き換え) は、次の承認の物に当たらなければ人の承認なしに、担当 agent が別の AI の確認と戻し方 (退避) を用意して進める。人の承認が要るのは、お金・顧客の実名や個人情報を外に出す事 (公開・掲載・第三者へ渡す)・価格/契約/法的表記・顧客のサーバやアカウントや管理画面の変更・歯止め (宛先の機械検証・上限・重複防止) の無い外への送信・データの削除だけ。相手や顧客の名前・個人情報は、自分の非公開の置き場 (非公開の GitHub・会社の Drive・控え・自社のサーバと DB・手元の file と commit・AI の記録) には聞かずに入れ、名前を理由に消さない・伏せない・止めない (公開の repo や社外の人と共有する repo への commit は外に出す事に当たる。鍵と login の状態は今までどおり file に入れず、契約で消すと約束した物は、本人の承認を取って約束どおり消す。本人が 2026-12-29 に選んだ線、字は AI の案)。決めを記録に書く時は誰の言葉かを書く (本人の逐語・日付・元、または「AI の案」)。AI が置いた上限・時間帯・除外を本人の決めとして書かない。承認を似た物・増えた分へ広げない。人から軽くない頼みを受けたら、始める前に すり合わせの深さ の 1 行 (中・重は続けて 3 行) を見せる。
<!-- estate:guard:end -->
