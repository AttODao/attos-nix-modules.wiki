# HyperMonitor power

[HyperMonitor](module-hypermonitor) の dashboard からこのホストをスリープ・シャットダウンするための unit と、動いている作業・機械の前の login の一覧（[attos-jobs](module-attos-jobs) の状態）の公開を用意します。操作される側のホスト（例 attodesk）で有効にします。

**Scope:** NixOS のみ。Home Manager 設定はなく、Docker は使いません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.hypermonitor-power.enable` | boolean | `false` | Whether to enable the units a HyperMonitor dashboard starts (through attos-deck-agent) to suspend or power off this host, `hypermonitor-suspend.service` and `hypermonitor-poweroff.service`; the dashboard checks the host's running jobs first. |
| `modules.hypermonitor-power.publishJobs` | boolean | `true` | Publish the attos-jobs status (`/run/attos-jobs/status.json`: running jobs and local logins) as `attos-jobs.json` next to the host report (modules.host-report publish), where the dashboard reads it before suspending or powering off (`[[hosts]] jobs`). Needs modules.attos-jobs and the host-report publisher. |

<!-- attos-options:end -->

生成されるもの:
- unit `hypermonitor-suspend.service`・`hypermonitor-poweroff.service`（root、`Type=exec`）：2秒待ってから logind 経由で `systemctl suspend`／`poweroff` を実行します。待つのは agent の応答と SSH の session が先に戻るためで、logind を通すので [shutdown-hold](module-shutdown-hold) などの delay inhibitor は効いたままです。どちらも有効化（`wantedBy`）はされず、start されたときだけ動きます。
- attos-deck-agent の許可リスト（`modules.attos-deck.agent.settings.units`）に、この2つの unit の `start` と `status` だけを足します。
- `publishJobs`（既定 true）：`/run/attos-jobs/status.json` を host-report の公開 directory に `attos-jobs.json` として link します（darkhttpd が link をたどり、attos-jobs が5秒ごとに置き換えるファイルを読みます）。新しい port・firewall・資格情報は要りません。

dashboard 側の動き:
- `modules.hypermonitor` の `hosts.*.suspendUnit`・`poweroffUnit` にこの unit 名を、`jobs` に `http://<ホスト>:9180/attos-jobs.json` を書きます。`jobs` が無いと設定の検証で落ちます。
- server は操作の直前に `jobs` を読み、作業（heavy・CI・遠隔 login・監視中の unit）かローカルの login がある間、読めない・60秒より古い間、終了処理中の間は断ります（UI のボタンを無効にするだけではありません）。断った操作も操作履歴に残ります。

## 利用側が用意するもの

- `modules.attos-deck.agent`（dashboard はこの agent 経由で unit を start します）。
- `publishJobs` を使うなら `modules.attos-jobs`（0.2.0 以降。`localSessions` を出します）と `modules.host-report.publish`。
- 自動でスリープ・シャットダウンする仕組みではありません。人が dashboard で確認して押したときだけ動きます。
