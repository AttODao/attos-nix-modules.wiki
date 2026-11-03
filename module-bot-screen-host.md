# bot-screen-host

Hermes Bot Screen（TigerVNC Xvnc + Xfce core）とcomputer_use（cua-driver）を、このmachineで動かすためのpackageとfontを入れる。HermesのterminalがSSH backend（`terminal.backend: ssh`）でこのmachineを指すと、Hermesは`bot_desktop.placement`（既定`auto`）によりBot Screenとcua-driverをSSH越しにここで起動する。scopeはNixOSのみ、依存なし。Hermes本体（gateway）を動かすhostは[Hermes](module-hermes)の`botDesktop`を使い、同じlistが入る。

## option

| option | 型 | 既定 | 説明 |
| --- | --- | --- | --- |
| `modules.bot-screen-host.enable` | bool | false | 下のpackageをsystemPackages、DejaVuとNoto CJK（Sans）をfontへ入れる |
| `modules.bot-screen-host.packages` | list of package（read-only、internal） | — | TigerVNC、xfwm4・xfce4-panel・xfdesktop・xfce4-settings・xfce4-terminal、dbus、xauth・xdpyinfo・setxkbmap・xprop・xsetroot・xset、at-spi2-core、`attopkgs.cua-driver`、`attopkgs.virtualgl` |

## 利用側の前提

- SSHで入るuser（例: `hermes`）、鍵、firewall、到達経路は利用側が用意する。HermesはSSHのuserのまま（`pn` userが無いので）Xvnc・Xfce・cua-driverを起動し、作業fileは`/tmp/hermes-bot-desktop/<profile>/`に置く。
- GPUでGLのappを描画するなら、そのuserに`/dev/dri`のrender node（またはcard）を開ける権限を与え、`vglrun -d /dev/dri/cardN <app>`で起動する。
- Hermes側のprofile（`terminal.backend: ssh`、toolsetの`computer_use`、`bot_desktop.*`）はNixの外で`hermes config set`する。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/bot-screen-host/default.nix)
