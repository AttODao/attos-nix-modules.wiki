# host-report

NixOS専用。`modules.host-report.enable = true`でrootが状態を収集し、非特権readerはJSONを読むだけにします。Home Manager、公開service registry、既存サービスへの権限追加は不要です。collectorはstdlibのみのPython（`writers.writePython3Bin`）、HTTPは利用ホストの`pkgs.darkhttpd`を使います。packageのversionは利用側のlockに従います。

## 公開option

すべて`modules.host-report`の下です。

| option | 型 | 既定値・条件 |
| --- | --- | --- |
| `enable` | bool | false |
| `onCalendar` | nonEmptyStr | `*:0/15`。timerはPersistent、random delay最大30秒 |
| `readerGroup` | nullOr nonEmptyStr | null。既存groupをconsumerが供給 |
| `publish.enable` | bool | false。firewallは開けない |
| `publish.address` | nullOr nonEmptyStr | null。publish有効時必須の明示bind address |
| `publish.port` | port | 9180 |
| `fetch.<host>.url` | HTTP(S) URL | fetch全体は{}。keyは自ホストと異なる安全なhostname |
| `alert.enable` | bool | false。MTAをconsumerが供給 |
| `alert.to` | nullOr str | null。有効時必須、CR/LF不可 |
| `alert.from` | nullOr str | nullならroot@host、指定時はFromとenvelope sender（`-f`）へ反映、CR/LF不可 |
| `alert.sendmail` | 絶対path文字列 | `/run/wrappers/bin/sendmail`。`-t -oi`対応 |
| `alert.repeatInterval` | 正整数（秒） | 86400 |
| `alert.staleAfter` | 正整数（秒） | 3600。future timestampもclock skewとして報告 |
| `alert.authFailures` | 正整数 | 20件/収集interval。journal行数で、ログイン試行数とは限らない |
| `alert.diskPercent` | 1–100 | 90 |
| `logChecks.<name>.units` | listOf str | 対象system unit。空listはsudo identifier限定 |
| `logChecks.<name>.pattern` | Python regex | 必須。named group `user`・`command`・`action`だけを短い例として保存 |
| `logChecks.<name>.ipPattern` | nullOr regex | null。最初のcaptureをIPとして検証して上位10件を集計 |
| `logChecks.<name>.failure` | bool | true。falseは認証失敗アラートの対象外 |

`logChecks`は該当native serviceの有効時だけ既定checkを追加し、consumerが上書きできます。SSH認証失敗、SSH成功、sudoのuserと実行ファイル（引数なし）、Fail2ban Ban/Unban、Dovecot/Postfix/Forgejo/Vaultwarden認証失敗を扱います。SSH成功・sudo・Ban/Unbanは別項目で、認証失敗のしきい値に入りません。

## 保存とJSON

- `/var/lib/host-report/<host>.json`: schema=1、host、generated_at（UTC）、interval_start、system（current/booted/reboot_required・boot artifact差分）、uptime/load/memory、failed_units、containers/instances、disks/btrfs/smart、wireguard、nft_dynamic_sets、security、security_24h、errors、fetch、problems。
- `<peer>.json`: 最後に正常取得したpeerのJSON。4MiBまで、host/schemaとalert対象fieldを検証しatomic置換。失敗時は古いfileを残し、自ホストのfetch.ok=falseとunreachable/stale問題を更新。
- `private/state.json`: journal cursor、ローリング24時間の件数（最大2048 interval）、最後の送信時刻・問題キー。root専用0700 directory、0600 file。
- report directoryは0750。readerGroup指定時はroot:group・JSON 0640、未指定時はroot:root・JSON 0600。
- publish時だけ`/var/lib/host-report-publish/<host>.json`（0644）へ複製。専用0755 directoryには自ホストfileだけを置き、DynamicUser・ProtectSystem=strict・書込権限なしのHTTP processへ渡します。private stateやpeer fileは配信しません。

生ログ、healthcheckの出力、Docker環境変数、sudo引数、WireGuard秘密鍵/PSKはJSONへ出しません。短い例は許可したregex captureだけです。WireGuardは公開鍵・allowed IP・最終handshakeだけを選択します。

journalは前回cursor以降、初回は直近15分。cursor消失時は直近15分を再読してcoverage警告を出します。1回50001行を上限に読み、上限到達は異常として報告します。journal vacuumや長時間停止による履歴欠落は復元しません。24時間集計は取得できたintervalの合計です。

## アラートと制約

新しい問題キーを検出したら即送信し、継続はrepeatIntervalごと、解消はresolvedを送ります。送信失敗では送信状態を進めず、次回再試行します。メールは問題キー・unit名・件数・上位IPなどの短い要約です。対象はstale/unreachable、収集エラー、failed unit、disk、Btrfs error counter、SMART、停止container、Running/Stopped以外のIncus instance（Error等）、認証失敗です。reboot要否・WireGuardの非接続・Stoppedのinstance（Incusは前回の起動状態を復元するため、意図的な停止と区別できない）は状態情報で、単独では警報にしません。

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
