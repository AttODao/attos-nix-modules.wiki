# HyperMonitor bridge

Hermes の朝の Brief（`<hermesHome>/cache/morning-brief/<日付>/` の `facts.json`・`brief.json`・`news-*.json`）、Kanban の件数・blocked のカード・次の cron の実行時刻、Hermes のイベント（Kanban・cron・更新 PR のレビュー・chat の質問）を、[HyperMonitor](module-hypermonitor) の server の ingest listener へ送る `hypermonitor bridge` を動かします。`hermesPackage` を書くと、dashboard からの回答とカードの再開を Hermes の CLI で行います。それ以外では Hermes の home は読み取るだけです。

**Scope:** NixOS のみ。Home Manager 設定はなく、Docker は使いません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.hypermonitor-bridge.categories.*.id` | string matching the pattern [A-Za-z0-9._:-]+ | — | News category id (the `<id>` of `news-<id>.json`). |
| `modules.hypermonitor-bridge.categories.*.label` | non-empty string | — | Tab label shown for the category. |
| `modules.hypermonitor-bridge.chatUrl` | null or string matching the pattern https?://[^[:space:]]*[{]session[}][^[:space:]]* | `null` | Page of a chat session, `{session}` replaced by the session id (where a chat question is answered). |
| `modules.hypermonitor-bridge.enable` | boolean | `false` | Whether to enable the HyperMonitor bridge: sends the Hermes morning Brief, the Kanban/cron summary and Hermes events to a HyperMonitor server's ingest listener (read-only access to the Hermes home unless `hermesPackage` is set). |
| `modules.hypermonitor-bridge.hermesHome` | string | `"/var/lib/hermes/.hermes"` | Hermes home (HERMES_HOME) read by the bridge: `cache/morning-brief/<date>/`, `kanban.db`, `cron/jobs.json` and `cron/output/`, `state.db` (webhook runs), `cache/hypermonitor/notices/`. |
| `modules.hypermonitor-bridge.hermesPackage` | null or package | `null` | Hermes package whose `bin/hermes` the bridge runs for answers and card resumes sent from the dashboard (`hermes kanban comment` / `unblock`, fixed arguments, no shell). Setting it makes the Hermes home writable for the unit (the CLI writes `kanban.db`) and allows writable executable memory (Python); null takes no commands and keeps the home read-only.  |
| `modules.hypermonitor-bridge.historyDays` | integer between 1 and 90 (both inclusive) | `7` | Days of Kanban, cron and webhook history the bridge sends on its first start. |
| `modules.hypermonitor-bridge.package` | null or package | `null` | HyperMonitor package (bin/hypermonitor); null uses attopkgs.hypermonitor. |
| `modules.hypermonitor-bridge.promptListen` | null or string matching the pattern 127[.][0-9]+[.][0-9]+[.][0-9]+:[0-9]+ | `null` | IPv4 loopback address where the bridge receives Hermes' outbound webhook for chat questions (`hooks.outbound` with the events `on_session_prompt` and `on_session_prompt_settled`, url `http://<address>/prompt`); they become events that link to the chat. Needs `chatUrl`. With `hermesPackage` too, they can be answered from the dashboard: the bridge runs a small helper with that package's Python, which answers through the gateway's control socket and Hermes' own client (no secret, no listener).  |
| `modules.hypermonitor-bridge.results` | attribute set of (one of "host_alert", "pr_review", "ci_failure", "pr_merged", "price_watch", "brief", "cron") | `{ }` | Job family of the results of a Hermes cron job (`cron:<job id>`) or webhook route (`webhook:<route name>`); each result becomes an event of that kind on the dashboard (host alerts and CI failures as warnings). Sources without an entry are `cron`; a failed run is `job_failed` whatever its family.  |
| `modules.hypermonitor-bridge.server` | string matching the pattern https?://[^/[:space:]]+/? | — | Base URL of the server's ingest listener (`modules.hypermonitor` `ingestListen`); that server must list this host in `ingestPeers`. |
| `modules.hypermonitor-bridge.settleSeconds` | null or (positive integer, meaning &gt;0) | `null` | Seconds a day's Brief files must stay unchanged before they are sent; null keeps the bridge default (30). |
| `modules.hypermonitor-bridge.stateDirectory` | string matching the pattern [a-z][a-z0-9-]* | `"hypermonitor-bridge"` | Name of the state directory under /var/lib (what was uploaded, so restarts send nothing again). |
| `modules.hypermonitor-bridge.user` | non-empty string | `"hermes"` | Existing user the bridge runs as; it must be able to read the Hermes home. The unit mounts the file system read-only except its state directory. |

<!-- attos-options:end -->

生成されるもの:
- unit `hypermonitor-bridge.service`：`user`（既定 `hermes`。Hermes の home を読める既存の user）で動き、`ProtectSystem=strict` で state directory（既定 `/var/lib/hypermonitor-bridge`）以外は読み取りだけです。`hermesPackage` を書いたときだけ Hermes の home を書けるようにし（CLI が `kanban.db` に書く）、`MemoryDenyWriteExecute` を外します（Python）。bridge 自身は `kanban.db` を読み取りでしか開きません。
- 設定（`server`・`hermes_home`・`state_dir`・`timezone`・`categories`・`history_days`、`hermes_bin`・`prompt_listen`・`chat_url`）を option から生成し、build 時に `hypermonitor check-config --bridge` で検証します。

動き:
- 日付ごとの directory を5秒ごとに見て、ファイルが30秒（`settleSeconds`）変わらず、`facts.json`・`brief.json`・ニュースがそろったら送ります。変わるたびに送り直します。
- 送った状態は state directory に残すので、初回の起動で過去の分を1回送り、再起動では何も送りません。server が止まっていても、5秒から最大5分の間隔で送り直します。
- 60秒ごとに `kanban.db` と `cron/jobs.json` から集計を送ります。
- 10秒ごとにイベントを送ります：Kanban の `task_events`（block・回答待ち・完了・失敗・comment。使う列があるかを毎回確かめ、無ければその部分だけ不明にする）、`cron/output` の新しい結果（cron の `deliver` が `local` でも Hermes は書く）、`state.db`（読み取り専用）の終わった webhook の実行の最後の返答、`cache/hypermonitor/notices/*.txt`（cron でも webhook でもない script の結果）、`cache/update-review/*/result.json`（更新 PR のレビュー）。初回は `historyDays` 日前から読みます。
- `results` で cron job（`cron:<job id>`）・webhook route（`webhook:<route>`）の結果の種類を決めます（`host_alert`・`pr_review`・`ci_failure`・`pr_merged`・`price_watch`・`brief`。無ければ `cron`）。`host_alert`・`ci_failure` は warn。失敗した実行は種類にかかわらず `job_failed`（error）。`[SILENT]` と空の出力はイベントになりません。Hermes の定期ジョブを Telegram へ送らず dashboard で読むための設定です。
- `hermesPackage` があると、server の命令を long poll で受け、回答は `hermes kanban comment --author hypermonitor -- <card> <本文>` と `hermes kanban unblock -- <card>`、再開は `unblock` だけを固定の引数で実行します（shell なし、環境は最小、60秒で打ち切り、同じ命令は二度実行しない）。
- `promptListen`・`chatUrl` があると、Hermes の `hooks.outbound`（`on_session_prompt`・`on_session_prompt_settled`、url `http://<promptListen>/prompt`）から chat の clarify・承認の問いを受け、chat への link 付きのイベントにします。chat の問いには dashboard から答えられません。

## 利用側が用意するもの

- server 側の `ingestListen`・`ingestPeers`（このホストの address）・必要なら `ingestInterface`。
- `server` に ingest listener の URL（例 `http://10.0.0.1:8651`）。
- `categories`：ニュースの分類の表示名（並び順）。書かない分類は id のまま後ろに並びます。
- 回答・再開を使うなら `hermesPackage`（例 `config.services.hermes-agent.package`）。
- chat の質問を出すなら `promptListen`・`chatUrl` と、Hermes の設定 `hooks.outbound`（`url = "http://<promptListen>/prompt"`、`events = [ "on_session_prompt" "on_session_prompt_settled" ]`）。
