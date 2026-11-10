# bot-screen-host

Hermes Bot Screen（TigerVNC Xvnc + Xfce core）とcomputer_use（cua-driver）を、このmachineで動かすためのpackageとfontを入れる。HermesのterminalがSSH backend（`terminal.backend: ssh`）でこのmachineを指すと、Hermesは`bot_desktop.placement`（既定`auto`）によりBot Screenとcua-driverをSSH越しにここで起動する。scopeはNixOSのみ、依存なし。Hermes本体（gateway）を動かすhostは[Hermes](module-hermes)の`botDesktop`を使い、同じlistが入る。

## option

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.bot-screen-host.enable` | boolean | `false` | Whether to enable packages for hosting a Hermes Bot Screen on this machine for a Hermes whose SSH terminal backend points here (TigerVNC Xvnc + Xfce core, cua-driver, VirtualGL, DejaVu and Noto CJK fonts). |

<!-- attos-options:end -->

## 利用側の前提

- SSHで入るuser（例: `hermes`）、鍵、firewall、到達経路は利用側が用意する。HermesはSSHのuserのまま（`pn` userが無いので）Xvnc・Xfce・cua-driverを起動し、作業fileは`/tmp/hermes-bot-desktop/<profile>/`に置く。
- GPUでGLのappを描画するなら、そのuserに`/dev/dri`のrender node（またはcard）を開ける権限を与え、`vglrun -d /dev/dri/cardN <app>`で起動する。
- Hermes側のprofile（`terminal.backend: ssh`、toolsetの`computer_use`、`bot_desktop.*`）はNixの外で`hermes config set`する。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/bot-screen-host/default.nix)
