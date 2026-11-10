# shutdown-hold

SSHなど外部からのuser session（Remote=yes）が残っている間、logind経由のshutdown・rebootを遅らせる。SSHが切れた後も動き続けるprocess（HermesのBot Screen等）が持つsessionも数える。scopeはNixOSのみ、依存なし。

## option

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.shutdown-hold.cancelOnLocalLogin` | boolean | `true` | Cancel a shutdown that is still waiting for remote sessions when someone logs in locally again after the local sessions were ended, so the machine does not power off under the new session. |
| `modules.shutdown-hold.enable` | boolean | `false` | Whether to enable delaying shutdown and reboot requested through logind while remote (SSH) user sessions exist, including sessions kept by processes they left running such as a Hermes Bot Screen; local sessions are ended meanwhile so the desktop is not left open. |
| `modules.shutdown-hold.localSessionGrace` | unsigned integer, meaning &gt;=0 | `0` | Seconds the local sessions stay open after a shutdown request before they are ended, so the user can still stop the remote work (e.g. from the attos-jobs panel). 0 ends them at once. |
| `modules.shutdown-hold.maxDelay` | non-empty string | `"12h"` | Upper bound of the wait, written to logind's InhibitDelayMaxSec (which also bounds every other delay inhibitor, such as screen lockers before sleep). |

<!-- attos-options:end -->

## 動作

- `shutdown-hold.service`（root）が5秒ごとに`loginctl`でsessionを見る。Class=user*でRemote=yesのsessionがあれば、`systemd-inhibit --what=shutdown --mode=delay`の鍵を取り、無くなれば外す。
- 鍵がある間にshutdown・reboot（`systemctl poweroff`、desktopの電源menu、greeterのbutton等、logind経由のもの）が要求されると、logindはsessionが無くなる（鍵が外れる）か`maxDelay`までshutdownを待つ。待つ間はserviceがlocalのuser sessionを1回終了し、desktopを開いたままにしない（greeterに戻る）。終了するのは要求から`localSessionGrace`秒後で、その前にremote sessionが無くなればそのままshutdownが進む。
- 待っている間に、要求の時点で無かったlocal user sessionが始まると（greeterからの再ログイン、TTYのlogin等）、`cancelOnLocalLogin`が真ならshutdownを取り消す。logindには保留中のPowerOff・Rebootを取り消すcallが無いので、1年後のdry-runのscheduled shutdown（`ScheduleShutdown dry-poweroff`）を予約してすぐ`CancelScheduledShutdown`し、保留中の操作ごと消す（logindはcancelで遅延中の操作も捨てる）。journalに`shutdown cancelled`が出る。その後remote sessionが終わっても電源は切れない。
- 待っている間も新しいSSH接続は受け付け、待ちが延びる。
- `systemctl poweroff --force`・`-i`（inhibitorを無視）など、logindの待ちを通らない操作は対象外。
- 確かめるとき: `systemd-inhibit --list`に`shutdown-hold`の行（mode delay）が出る。何が待たせているかは[attos-jobs](module-attos-jobs)の`attos-jobs list`で見て、`stop`で止められる。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/shutdown-hold/default.nix)
