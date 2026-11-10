# login-pin

固定ユーザー`attodao`のgreetdとTTY loginに、6桁PINによる追加のPAM認証経路を設定します。

**Scope:** NixOSのみ。独自moduleの自動依存なし。HMユーザーの登録は不要です。ログイン画面は[Greeter](module-greeter)を参照してください。

## Packageとバージョン

- 照合は標準PAM packageの`pam_userdb.so`（nixpkgsのlinux-pamはBerkeley DB 4.8でbuild）。独自checkerはありません。
- `set-login-pin`はGo program `attopkgs.login-pin`（`login-pin set`）のbinary wrapperで、`pkgs.mkpasswd`・`pkgs.db4`の`db_load`・`pkgs.coreutils`の`stty`をPATHに置きます。独立したupstream version・取得archive・OCI tagはありません。
- PIN DBはBerkeley DB hash形式で、keyがユーザー名、valueがcrypt(3)形式のhash（helperはyescrypt `$y$...`）。これは認証形式でありpackage versionではありません。

## 設定項目

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.login-pin.enable` | boolean | `false` | Whether to enable 6-digit PIN authentication for one account on greetd and TTY login. |
| `modules.login-pin.pinDatabaseFile` | null or string | `null` | Absolute runtime path of the pam_userdb database (ending in .db); required when enabled. Supply a decrypted secret, or point at /etc/security/login-pin/pins.db to manage it on the host with the installed set-login-pin command. |
| `modules.login-pin.user` | null or non-empty string | `null` | Only account that may log in with a PIN; required when enabled. Other users skip the PIN prompt and authenticate with their password. |

<!-- attos-options:end -->

関連する標準optionと実行時入力:

- `security.pam.services.greetd`・`security.pam.services.login`だけを変更。`unixAuth = true`、`rules.auth.login-pin.control = "sufficient"`。
- PIN rule群（`pam_faillock preauth`・`pam_faildelay`・`pam_succeed_if`・`pam_userdb`）は、NixOSが挿入する早期pam_unix（gnome-keyring・zfs・`failDelay`などが有効なときの`unix-early` rule）より前に置きます。先頭のpromptがPIN promptになり、PINかpasswordのどちらか1回の入力でログインできます。
- `pam_userdb.so`へ`db=<DB pathから.dbを除いたpath> crypt=crypt`を指定。pam_userdbが入力をPAM_AUTHTOKに保存し、PIN一致なら十分条件として認証完了、不一致なら`unix-early`（本moduleが`try_first_pass`を付与）と`pam_unix try_first_pass`が同じ入力をpasswordとして再利用します。PINでログインした場合、`pam_gnome_keyring`はkeyringをpasswordで解錠できません（session側の`auto_start`で起動だけ行います）。
- `sops.secrets."login-pin/pins.db"`が**存在しない**場合: DBは`/etc/security/login-pin/pins.db`。activationがroot所有0700のdirectoryを作り、`set-login-pin`をsystem packageへ追加。
- 上記SOPS secretが**存在する**場合: DBはsecretの`path`。pathは`.db`で終わる必要があります（assertion）。helperとdirectory作成activationは追加しません。
- `users.users.attodao`、`services.greetd`、SOPSのimport・秘密・権限はconsumerが設定します。このmodule自体はgreetdやSSH serverを有効化しません。

## 設定例

### ローカルでPIN DBを管理

```nix
{
  users.users.attodao.isNormalUser = true;
  modules.login-pin.enable = true;
}
```

適用後、root権限で対話的に登録します。

```sh
sudo set-login-pin attodao
```

helperは確認入力を求め、ASCII数字6桁だけを許可し、`mkpasswd --method=yescrypt --stdin`でhash化してDBをroot所有0600で原子的に置き換えます。PINはstdin経由で`mkpasswd`へ渡し、process argumentsへ載せません。入力中は`stty -echo`で表示を止め、中断時も戻します。

### SOPSでPIN DBを管理

利用側flakeへ`sops-nix` inputを追加し、`nixosSystem.modules`に`inputs.sops-nix.nixosModules.sops`を追加した上で設定します（共有flakeにはSOPSのimportはありません）。

```nix
{
  users.users.attodao.isNormalUser = true;
  modules.login-pin.enable = true;
  sops.secrets."login-pin/pins.db" = {
    format = "binary";
    sopsFile = ./secrets/login-pin.db; # sops暗号化済みのBerkeley DB
    owner = "root";
    group = "root";
    mode = "0400";
  };
}
```

DBはローカルで作成してから暗号化します（PINは対話入力し、shell履歴へ残さない）。

```sh
read -r -s pin
hash="$(printf '%s\n' "$pin" | mkpasswd --method=yescrypt --stdin)"; unset pin
printf 'attodao\n%s\n' "$hash" | db_load -T -t hash login-pin.db
sops --encrypt --input-type binary --output-type binary login-pin.db > secrets/login-pin.db
```

## 設定の注意

- 対象ユーザーは`attodao`に固定です。helperは`attodao`以外を登録せず、PAMはDBに登録されたユーザーだけを照合します。SOPS DBへ他ユーザーを入れるとそのユーザーにもPIN経路が開くため、`attodao`だけを入れてください。SSH、sudo、他のPAMサービスにはPIN ruleを追加しません。Noctaliaの画面ロックまでPIN対応するという意味ではありません。
- 6桁の制約はhelperでの登録時に検査します。照合時は桁数を検査しません。
- PIN失敗で通常パスワード認証を禁止しません。6桁PINは低エントロピーです。DBが流出するとoffline総当たりの危険があり、yescryptだけで防ぎ切れません。
- `pam_faillock`で5回失敗すると300秒lockし、成功でtallyを戻します。`pam_faildelay`で失敗ごとに3秒遅延します。
- ローカルDBは可変データとして保持し、activationで内容を上書きしません。SOPS管理に切り替えるとhelperは導入されなくなり、既存の`/etc/security/login-pin`のDBは自動削除されません。

### 旧PBKDF2形式からの移行

以前の`attodao.pbkdf2`（PBKDF2-SHA256）とは互換性がありません。移行後に再登録してください。

- ローカル: 適用後に`sudo set-login-pin attodao`を実行し、不要になった`/etc/security/login-pin/attodao.pbkdf2`を削除します。
- SOPS: `sops.secrets."login-pin/attodao.pbkdf2"`を上記の`"login-pin/pins.db"`（binary DB）へ置き換えます。旧secretを残しても使われません。
- 再登録までの間、PIN経路は失敗し通常のパスワード認証だけが使えます。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/login-pin/default.nix): enable。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/login-pin/nixos.nix): SOPS検出、helper生成、PAM rule。
- [login-pin](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/packages/by-name/lo/login-pin/main.go): 対話的なPIN DB生成（`set-login-pin`）。testはmkpasswd・db_loadで実DBを作り`db_dump`で形式を確認します。
