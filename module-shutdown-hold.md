# shutdown-hold

SSHなど外部からのuser session（Remote=yes）が残っている間、logind経由のshutdown・rebootを遅らせる。SSHが切れた後も動き続けるprocess（HermesのBot Screen等）が持つsessionも数える。scopeはNixOSのみ、依存なし。

## option

| option | 型 | 既定 | 説明 |
| --- | --- | --- | --- |
| `modules.shutdown-hold.enable` | bool | false | `shutdown-hold.service`と`InhibitDelayMaxSec`を入れる |
| `modules.shutdown-hold.maxDelay` | string | `"12h"` | 待つ上限。logindの`InhibitDelayMaxSec`へ書く（`"infinity"`も可）。sleep前のscreen locker等、ほかのdelay inhibitorの上限にもなる |
| `modules.shutdown-hold.localSessionGrace` | 非負整数（秒） | 0 | shutdown要求からlocal sessionを終了するまでの猶予。その間に[attos-jobs](module-attos-jobs)のpanelで作業を止めるか待つかを選べる |
| `modules.shutdown-hold.cancelOnLocalLogin` | bool | true | 待っている間に新しいlocal sessionが始まったら（終了させた後の再ログイン等）、待っているshutdownを取り消す |

## 動作

- `shutdown-hold.service`（root）が5秒ごとに`loginctl`でsessionを見る。Class=user*でRemote=yesのsessionがあれば、`systemd-inhibit --what=shutdown --mode=delay`の鍵を取り、無くなれば外す。
- 鍵がある間にshutdown・reboot（`systemctl poweroff`、desktopの電源menu、greeterのbutton等、logind経由のもの）が要求されると、logindはsessionが無くなる（鍵が外れる）か`maxDelay`までshutdownを待つ。待つ間はserviceがlocalのuser sessionを1回終了し、desktopを開いたままにしない（greeterに戻る）。終了するのは要求から`localSessionGrace`秒後で、その前にremote sessionが無くなればそのままshutdownが進む。
- 待っている間に、要求の時点で無かったlocal user sessionが始まると（greeterからの再ログイン、TTYのlogin等）、`cancelOnLocalLogin`が真ならshutdownを取り消す。logindには保留中のPowerOff・Rebootを取り消すcallが無いので、1年後のdry-runのscheduled shutdown（`ScheduleShutdown dry-poweroff`）を予約してすぐ`CancelScheduledShutdown`し、保留中の操作ごと消す（logindはcancelで遅延中の操作も捨てる）。journalに`shutdown cancelled`が出る。その後remote sessionが終わっても電源は切れない。
- 待っている間も新しいSSH接続は受け付け、待ちが延びる。
- `systemctl poweroff --force`・`-i`（inhibitorを無視）など、logindの待ちを通らない操作は対象外。
- 確かめるとき: `systemd-inhibit --list`に`shutdown-hold`の行（mode delay）が出る。何が待たせているかは[attos-jobs](module-attos-jobs)の`attos-jobs list`で見て、`stop`で止められる。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/shutdown-hold/default.nix)
