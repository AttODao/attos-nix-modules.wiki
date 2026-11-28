# HyperMonitor bridge

Hermes の朝の Brief（`<hermesHome>/cache/morning-brief/<日付>/` の `facts.json`・`brief.json`・`news-*.json`）と、Kanban の件数・blocked のカード・次の cron の実行時刻を、[HyperMonitor](module-hypermonitor) の server の ingest listener へ送る `hypermonitor bridge` を動かします。Hermes の home は読み取るだけです。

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
| `modules.hypermonitor-bridge.hermesHome` | string | `"/var/lib/hermes/.hermes"` | Hermes home (HERMES_HOME) read by the bridge: `cache/morning-brief/<date>/`, `kanban.db`, `cron/jobs.json`. |
| `modules.hypermonitor-bridge.hermesPackage` | null or package | `null` | Hermes package whose `bin/hermes` the bridge runs for answers and card resumes sent from the dashboard (`hermes kanban comment` / `unblock`, fixed arguments, no shell). Setting it makes the Hermes home writable for the unit (the CLI writes `kanban.db`) and allows writable executable memory (Python); null takes no commands and keeps the home read-only.  |
| `modules.hypermonitor-bridge.historyDays` | integer between 1 and 90 (both inclusive) | `7` | Days of Kanban and cron history the bridge sends on its first start. |
| `modules.hypermonitor-bridge.package` | null or package | `null` | HyperMonitor package (bin/hypermonitor); null uses attopkgs.hypermonitor. |
| `modules.hypermonitor-bridge.promptListen` | null or string matching the pattern 127[.][0-9]+[.][0-9]+[.][0-9]+:[0-9]+ | `null` | IPv4 loopback address where the bridge receives Hermes' outbound webhook for chat questions (`hooks.outbound` with the events `on_session_prompt` and `on_session_prompt_settled`, url `http://<address>/prompt`); they become events that link to the chat. Needs `chatUrl`.  |
| `modules.hypermonitor-bridge.server` | string matching the pattern https?://[^/[:space:]]+/? | — | Base URL of the server's ingest listener (`modules.hypermonitor` `ingestListen`); that server must list this host in `ingestPeers`. |
| `modules.hypermonitor-bridge.settleSeconds` | null or (positive integer, meaning &gt;0) | `null` | Seconds a day's Brief files must stay unchanged before they are sent; null keeps the bridge default (30). |
| `modules.hypermonitor-bridge.stateDirectory` | string matching the pattern [a-z][a-z0-9-]* | `"hypermonitor-bridge"` | Name of the state directory under /var/lib (what was uploaded, so restarts send nothing again). |
| `modules.hypermonitor-bridge.user` | non-empty string | `"hermes"` | Existing user the bridge runs as; it must be able to read the Hermes home. The unit mounts the file system read-only except its state directory. |

<!-- attos-options:end -->

生成されるもの:
- unit `hypermonitor-bridge.service`：`user`（既定 `hermes`。Hermes の home を読める既存の user）で動き、`ProtectSystem=strict` で state directory（既定 `/var/lib/hypermonitor-bridge`）以外は読み取りだけです。
- 設定（`server`・`hermes_home`・`state_dir`・`timezone`・`categories`）を option から生成し、build 時に `hypermonitor check-config --bridge` で検証します。

動き:
- 日付ごとの directory を5秒ごとに見て、ファイルが30秒（`settleSeconds`）変わらず、`facts.json`・`brief.json`・ニュースがそろったら送ります。変わるたびに送り直します。
- 送った状態は state directory に残すので、初回の起動で過去の分を1回送り、再起動では何も送りません。server が止まっていても、5秒から最大5分の間隔で送り直します。
- 60秒ごとに `kanban.db` と `cron/jobs.json` から集計を送ります。

## 利用側が用意するもの

- server 側の `ingestListen`・`ingestPeers`（このホストの address）・必要なら `ingestInterface`。
- `server` に ingest listener の URL（例 `http://10.0.0.1:8651`）。
- `categories`：ニュースの分類の表示名（並び順）。書かない分類は id のまま後ろに並びます。
