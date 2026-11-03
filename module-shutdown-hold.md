# shutdown-hold

SSHなど外部からのuser session（Remote=yes）が残っている間、logind経由のshutdown・rebootを遅らせる。SSHが切れた後も動き続けるprocess（HermesのBot Screen等）が持つsessionも数える。scopeはNixOSのみ、依存なし。

## option

| option | 型 | 既定 | 説明 |
| --- | --- | --- | --- |
| `modules.shutdown-hold.enable` | bool | false | `shutdown-hold.service`と`InhibitDelayMaxSec`を入れる |
| `modules.shutdown-hold.maxDelay` | string | `"12h"` | 待つ上限。logindの`InhibitDelayMaxSec`へ書く（`"infinity"`も可）。sleep前のscreen locker等、ほかのdelay inhibitorの上限にもなる |

## 動作

- `shutdown-hold.service`（root）が5秒ごとに`loginctl`でsessionを見る。Class=user*でRemote=yesのsessionがあれば、`systemd-inhibit --what=shutdown --mode=delay`の鍵を取り、無くなれば外す。
- 鍵がある間にshutdown・reboot（`systemctl poweroff`、desktopの電源menu、greeterのbutton等、logind経由のもの）が要求されると、logindはsessionが無くなる（鍵が外れる）か`maxDelay`までshutdownを待つ。待つ間はserviceがlocalのuser sessionを1回終了し、desktopを開いたままにしない（greeterに戻る）。
- 待っている間も新しいSSH接続は受け付け、待ちが延びる。
- `systemctl poweroff --force`・`-i`（inhibitorを無視）など、logindの待ちを通らない操作は対象外。
- 確かめるとき: `systemd-inhibit --list`に`shutdown-hold`の行（mode delay）が出る。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/shutdown-hold/default.nix)
