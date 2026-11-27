# HyperMonitor bridge

Hermes の朝の Brief（`<hermesHome>/cache/morning-brief/<日付>/` の `facts.json`・`brief.json`・`news-*.json`）と、Kanban の件数・blocked のカード・次の cron の実行時刻を、[HyperMonitor](module-hypermonitor) の server の ingest listener へ送る `hypermonitor bridge` を動かします。Hermes の home は読み取るだけです。

**Scope:** NixOS のみ。Home Manager 設定はなく、Docker は使いません。

## 設定項目

<!-- attos-options:begin -->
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
