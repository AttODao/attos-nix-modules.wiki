# host-report

NixOS専用。`modules.host-report.enable = true`でrootが状態を収集し、非特権readerはJSONを読むだけにします。Home Manager、公開service registry、既存サービスへの権限追加は不要です。collectorはstdlibのみのPython（`writers.writePython3Bin`）、HTTPは利用ホストの`pkgs.darkhttpd`を使います。packageのversionは利用側のlockに従います。

## 公開option

すべて`modules.host-report`の下です。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.host-report.alert.authFailures` | positive integer, meaning &gt;0 | `20` | Matching failure events per collection interval before alerting. |
| `modules.host-report.alert.diskPercent` | integer between 1 and 100 (both inclusive) | `90` | Disk usage percentage triggering an alert. |
| `modules.host-report.alert.diskWritesPerDayGB` | null or (positive integer, meaning &gt;0) | `null` | Disk writes in decimal GB per rolling 24h above which to warn; null disables. Requires a complete history window; partial intervals are not extrapolated. |
| `modules.host-report.alert.enable` | boolean | `false` | Whether to enable deduplicated sendmail alerts and recovery notices. |
| `modules.host-report.alert.from` | null or string matching the pattern [^ ]+ | `null` | Optional From address; otherwise root@host. |
| `modules.host-report.alert.repeatInterval` | positive integer, meaning &gt;0 | `86400` | Seconds between reminders for ongoing problems. |
| `modules.host-report.alert.sendmail` | non-empty string | `"/run/wrappers/bin/sendmail"` | Absolute sendmail-compatible executable; the consumer supplies an MTA. Postfix queue paths are writable in the collector sandbox. |
| `modules.host-report.alert.smartPercentageUsed` | null or integer between 1 and 255 (both inclusive) | `80` | NVMe percentage used warning threshold; null disables this check. Spare at or below its threshold + 10 percentage points always warns. |
| `modules.host-report.alert.staleAfter` | positive integer, meaning &gt;0 | `3600` | Maximum report age in seconds, including remote reports. |
| `modules.host-report.alert.to` | null or string matching the pattern [^ ]+ | `null` | Recipient required when alerts are enabled. |
| `modules.host-report.enable` | boolean | `false` | Whether to enable root-collected, read-only host reports. |
| `modules.host-report.fetch.<name>.url` | string matching the pattern https?://[^[:space:]]+ | — | URL of the peer's JSON report. |
| `modules.host-report.logChecks.<name>.failure` | boolean | `true` | Count towards the authentication failure threshold; disable for successful logins, sudo and bans. |
| `modules.host-report.logChecks.<name>.ipPattern` | null or non-empty string | `null` | Optional regex whose first capture is validated as an IP address. |
| `modules.host-report.logChecks.<name>.pattern` | non-empty string | — | Event regex. Named user, command and action groups become bounded summaries. |
| `modules.host-report.logChecks.<name>.units` | list of non-empty string | `[ ]` | Journal system units to match. |
| `modules.host-report.onCalendar` | non-empty string | `"*:0/15"` | systemd calendar for collection and remote fetches. |
| `modules.host-report.publish.address` | null or non-empty string | `null` | Explicit local bind address, required when publishing; restrict access in the consumer firewall. |
| `modules.host-report.publish.enable` | boolean | `false` | Whether to enable HTTP publication of only this host's report (no firewall opening). |
| `modules.host-report.publish.port` | 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `9180` | Static HTTP listen port. |
| `modules.host-report.readerGroup` | null or non-empty string | `null` | Existing reader group; report directory is root:group 0750 and reports 0640. Private cursors and alert state remain root-only. |

<!-- attos-options:end -->

`logChecks`は該当native serviceの有効時だけ既定checkを追加し、consumerが上書きできます。SSH認証失敗、SSH成功、sudoのuserと実行ファイル（引数なし）、Fail2ban Ban/Unban、Dovecot/Postfix/Forgejo/Vaultwarden認証失敗を扱います。SSH成功・sudo・Ban/Unbanは別項目で、認証失敗のしきい値に入りません。

## 保存とJSON

- `/var/lib/host-report/<host>.json`: schema=1、host、generated_at（UTC）、interval_start、system（current/booted/reboot_required・boot artifact差分）、uptime/load/memory、failed_units、containers/instances、disks/btrfs/smart、disk_writes/swap_io、wireguard、nft_dynamic_sets、security、security_24h、errors、fetch、problems。
- `<peer>.json`: 最後に正常取得したpeerのJSON。4MiBまで、host/schemaとalert対象fieldを検証しatomic置換。失敗時は古いfileを残し、自ホストのfetch.ok=falseとunreachable/stale問題を更新。
- `private/state.json`: journal cursor、ローリング24時間の件数（最大2048 interval）、I/Oカウンタ履歴（boot ID付き、最大2048 sample）、最後の送信時刻・問題キー。root専用0700 directory、0600 file。
- report directoryは0750。readerGroup指定時はroot:group・JSON 0640、未指定時はroot:root・JSON 0600。
- publish時だけ`/var/lib/host-report-publish/<host>.json`（0644）へ複製。専用0755 directoryには自ホストfileだけを置き、DynamicUser・ProtectSystem=strict・書込権限なしのHTTP processへ渡します。private stateやpeer fileは配信しません。

生ログ、healthcheckの出力、Docker環境変数、sudo引数、WireGuard秘密鍵/PSKはJSONへ出しません。短い例は許可したregex captureだけです。WireGuardは公開鍵・allowed IP・最終handshakeだけを選択します。

journalは前回cursor以降、初回は直近15分。cursor消失時は直近15分を再読してcoverage警告を出します。1回50001行を上限に読み、上限到達は異常として報告します。journal vacuumや長時間停止による履歴欠落は復元しません。24時間集計は取得できたintervalの合計です。

## SMARTとI/O

`smartctl --json -H -A -i`の選択fieldだけを保存します（`-i`はmodel取得用）。未提供値はnull、serialは保存しません。schema=1の追加fieldとして扱い、旧peerのレポートも通知処理で読めます。

- 共通: `device`, `model`, `passed`, `exit_status`, `exit_status_meanings`, `temperature`（℃）, `power_on_hours`。
- `exit_status_meanings`: bit 0はcommand line parse、1はopen/identify失敗または低電力、2はSMART command/checksum、3はdisk failing、4はprefail属性threshold以下、5は過去のthreshold超過、6はerror log、7はself-test log。後半は主にATA用で、非zeroをすべて故障と断定せずFAILED/CHECKと詳細で区別します。
- `nvme`: `critical_warning`（数値）, `critical_warning_meanings`（0x01 spare below threshold、0x02 temperature、0x04 reliability degraded、0x08 read-only、0x10 volatile backup failed、0x20 PMR read-only）, `available_spare`, `available_spare_threshold`, `percentage_used`, `data_units_written`, `data_units_written_bytes`（1 unit = 512000 bytes）, `media_errors`, `unsafe_shutdowns`。percentage_usedは100%を超える値も保持します。
- `ata`: ID 5 `reallocated_sectors`, 197 `pending_sectors`, 198 `offline_uncorrectable`, 241 `total_lbas_written` のraw.value。241の単位はvendor依存なのでbytes換算しません。
- `disk_writes`: `/proc/diskstats`と`/sys/block/<dev>/device`から実ディスクを選択し、partition・dm・loop・zram等を除外。`device`, `write_sectors`（起動後累計、常に512 bytes/sector）, `count`（窓内sector）, `written_bytes_24h`を記録します。
- `swap_io`: `/proc/vmstat`の`pswpin`/`pswpout`ごとに`pages`（起動後累計）, `count`（窓内page）, `bytes_24h`を記録し、`page_size`はOSから取得します。swap専用の通知しきい値は設けず、書込増加の切り分けに利用します。

I/O各項目に`observed_seconds`, `window_complete`, `discarded_intervals`を併記します。24時間境界より前の直近sampleを1個保持し、窓内の**全体が観測できた区間だけ**を合計します。境界をまたぐ区間は配分せず除外するため、通常でも観測時間は24時間より1収集intervalほど短くなる場合があります（過大評価しない下限値）。長時間停止中も同一bootでカウンタが連続していれば差分は利用できます。boot ID変更・カウンタ減少・デバイス欠落をまたぐ区間は破棄し、窓の履歴不足または破棄区間があれば`window_complete=false`。外挿はせず、その間は書込警告を抑止します。24時間内に2048 sampleを超える手動起動等でも、履歴を切り詰めcoverage不足として扱います。

SMART形式の根拠は上流の[nvmeprint.cpp](https://github.com/smartmontools/smartmontools/blob/master/smartmontools/nvmeprint.cpp)、[ataprint.cpp](https://github.com/smartmontools/smartmontools/blob/master/smartmontools/ataprint.cpp)、[smartctl man](https://github.com/smartmontools/smartmontools/blob/master/smartmontools/smartctl.8.in)のEXIT STATUSです。

## アラートと制約

新しい問題キーを検出したら即送信し、継続はrepeatIntervalごと、解消はresolvedを送ります。送信失敗では送信状態を進めず、次回再試行します。メールは問題キー・unit名・件数・上位IPなどの短い要約です。対象はstale/unreachable、収集エラー、failed unit、disk、Btrfs error counter、SMART、停止container、Running/Stopped以外のIncus instance（Error等）、認証失敗です。reboot要否・WireGuardの非接続・Stoppedのinstance（Incusは前回の起動状態を復元するため、意図的な停止と区別できない）は状態情報で、単独では警報にしません。

SMART異常は `smart/<device>` とし、例えば `SMART /dev/nvme0 FAILED: critical_warning=0x04 (reliability degraded), percentage_used=225%, spare=100%, ...` のように原因と値を通知します。`smart-wear/<device>` はpercentage_usedが設定値以上、またはavailable_spareが機器のthreshold+10ポイント以下で警告します（spare判定は常時有効）。`disk-writes/<device>` は完全な履歴窓で観測書込量がdiskWritesPerDayGBを超過した場合だけ通知します。これらも既存の新規・継続・解消通知に従います。

root collectorはjournal、管理socket、nft、disk deviceへアクセスしますが、readerへその権限は渡しません。collectorはProtectSystem=strict、StateDirectory、PrivateTmp、NoNewPrivileges、低CPU/IO優先度を使用します。alert有効時はPostfixのqueue（`/var/lib/postfix/queue`または`/var/spool/postfix`）だけを追加の書込先にします。別MTAのqueue/sandbox互換性は利用側で検証が必要です。

fetchはrootで行い、HTTP proxy環境変数・redirectは使いません。HTTP自体は認証・暗号化を持たないため、信頼する専用link/VPNと送信元を限定したfirewallが必要です。公開internetへ配信しません。通知host自体の停止は通知できません。実機のservice log形式・disk ioctl・MTA送信・network到達性・Unix permissionを適用後に確認してください。

## 設定例

```nix
modules.host-report = {
  enable = true;
  readerGroup = "agent-reader"; # consumerが既存groupを用意する
  fetch.peer.url = "http://10.0.0.1:9180/peer.json";
  alert = {
    enable = true;
    to = "operator@example.org";
  };
};
modules.public-services."agent.example.org".hermes.readOnlyPaths = [
  "/var/lib/host-report"
];
```

配信側では`publish.enable = true; publish.address = "10.0.0.1";`を指定し、consumer firewallでreader hostからだけ9180/TCPを許可します。Hermes側のsandbox・private宛先egressを緩めず、rootが取得してファイル経由で渡します（[Hermes](module-hermes)）。

## ログ形式の参照

既定regexは以下の上流形式を参照します。採用versionの実ログで一致を確認し、変更は`logChecks`で調整します。

- [Fail2ban sshd filter](https://github.com/fail2ban/fail2ban/blob/master/config/filter.d/sshd.conf): Failed password、Invalid user、PAM authentication failure/from/rhost。
- [Dovecot filter](https://github.com/fail2ban/fail2ban/blob/master/config/filter.d/dovecot.conf): auth failed / rip。
- [Postfix filter](https://github.com/fail2ban/fail2ban/blob/master/config/filter.d/postfix.conf): SASL authentication failed / [IP]。
- [Forgejo auth.go](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/routers/web/auth/auth.go): Failed authentication attempt ... from。
- [Vaultwarden identity.rs](https://github.com/dani-garcia/vaultwarden/blob/main/src/api/identity.rs): Username or password is incorrect ... IP。
- [Fail2ban actions](https://github.com/fail2ban/fail2ban/blob/master/fail2ban/server/actions.py): Ban / Unban。

## 実装

[modules/host-report](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/host-report)のdefault.nix（API）、nixos.nix（既定check・unit）、host-report.py（collector/fetch/alert）を参照。
