# login-pin

固定ユーザー`attodao`のgreetdとTTY loginに、6桁PINによる追加のPAM認証経路を設定します。現在の作業ツリーを記述しています（moduleはgit HEADにも存在）。

**Scope:** NixOSのみ。独自moduleの自動依存なし。HMユーザーの登録は不要です。共有flakeのimportは[共通設定](Home)、ログイン画面は[Greeter](module-greeter)を参照してください。

## Packageとバージョン

- `pkgs.python3`、`pkgs.coreutils`、標準PAM packageの`pam_exec.so`を使用。利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。
- `check-login-pin`と`set-login-pin`は同directory内のscriptから生成します。独立したupstream version・取得archive・OCI tagはありません。
- helperが生成する形式は`pbkdf2_sha256$200000$<base64 salt>$<base64 hash>`。saltはランダム16 byteです。これは認証形式でありpackage versionではありません。

利用ホストのflakeで`HOST`を置換すると、実際のPAM versionを確認できます。

```sh
nix eval --raw --no-write-lock-file '.#nixosConfigurations.HOST.config.security.pam.package.version'
```

## 設定項目

| 独自option | 型 | 既定値・必須条件 |
| --- | --- | --- |
| `modules.login-pin.enable` | bool | `false`。有効時の追加独自入力なし。認証成功には実行時hashが必要 |

関連する標準optionと実行時入力:

- `security.pam.services.greetd`・`security.pam.services.login`だけを変更。`unixAuth = true`、`rules.auth.login-pin.control = "sufficient"`。
- PIN ruleは既存`unix`（なければ`login`）auth ruleのorderより10前。両ruleがない構成は評価時にエラー。
- `pam_exec.so`へ`quiet expose_authtok <checker>`を指定。PIN成功は十分条件となり、失敗時は後続の通常認証へ進みます。
- `sops.secrets."login-pin/attodao.pbkdf2"`が**存在しない**場合: hashは`/etc/security/login-pin/attodao.pbkdf2`。activationがroot所有0700のdirectoryを作り、`set-login-pin`をsystem packageへ追加。
- 上記SOPS secretが**存在する**場合: checkerのdirectoryはsecretの`path`の親directory。helperとdirectory作成activationは追加しません。ファイル名は必ず`attodao.pbkdf2`です。secret pathのbasenameだけを別名にしてもcheckerは追従しません。
- `users.users.attodao`、`services.greetd`、SOPSのimport・秘密・権限はconsumerが設定します。このmodule自体はgreetdやSSH serverを有効化しません。

## 設定例

### ローカルでPIN hashを管理

[共通設定](Home)の共有moduleをimport済みのNixOS設定です。

```nix
{
  users.users.attodao.isNormalUser = true;
  modules.login-pin.enable = true;
  # 通常パスワードは既存の安全な方式で設定・保持する。
}
```

適用後、root権限で対話的に登録します。PINをコマンド引数へ書かないでください。

```sh
sudo set-login-pin attodao
```

helperは確認入力を求め、ASCII数字6桁だけを許可し、hashをroot所有0600で保存します。PINはprivate fdでPythonへ渡し、process argumentsへ載せません。

### SOPSでhashを管理

利用側flakeへ`sops-nix` inputを追加し、`nixosSystem.modules`に`inputs.sops-nix.nixosModules.sops`を追加した上で設定します（共有flakeにはSOPSのimportはありません）。鍵と復号方式はconsumerで用意します。

```nix
{
  users.users.attodao.isNormalUser = true;
  modules.login-pin.enable = true;
  sops.defaultSopsFile = ./secrets.yaml; # 暗号化済み。平文hashではない
  sops.secrets."login-pin/attodao.pbkdf2" = {
    path = "/run/secrets/login-pin/attodao.pbkdf2";
    owner = "root";
    group = "root";
    mode = "0600";
  };
}
```

暗号化する値はhelperと同じPBKDF2形式のhashです。SOPS鍵やPIN/hashの平文をNix式・storeに入れないでください。

## 設定の注意

- 対象ユーザーは実装で`attodao`に固定です。独自のユーザーリストoptionはありません。SSH、sudo、他のPAMサービスにはPIN ruleを追加しません。Noctaliaの画面ロックまでPIN対応するという意味ではありません。
- checkerは許可ユーザー、6桁、hash形式、base64、100,000回以上のiterations、空でないsalt/hashを確認し、`hmac.compare_digest`で比較します。不足・不正hashはPIN経路を拒否します。
- PIN失敗で通常パスワード認証を禁止しません。6桁PINは低エントロピーです。hashが流出するとoffline総当たりの危険があり、PBKDF2だけで防ぎ切れません。root管理と権限を厳守してください。
- この実装には独自の試行回数制限・ロックアウトがありません。ホストのPAM全体のpolicyと物理アクセス対策を確認してください。
- ローカルhashは可変データとして保持し、activationで内容を上書きしません。SOPS管理に切り替えるとhelperは導入されなくなり、既存の`/etc/security/login-pin`のhashは自動削除されません。
- PAM変更は別の管理セッションと復旧手段を確保して適用し、greetd/TTYを実機で検証してください。評価・scriptテストはログイン成功の保証ではありません。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/login-pin/default.nix): enable。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/login-pin/nixos.nix): SOPS検出、生成script、PAM rule。
- [check-login-pin.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/login-pin/check-login-pin.py)、[set-login-pin.sh](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/login-pin/set-login-pin.sh): 照合と対話的生成。
- [test-check-login-pin.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/login-pin/test-check-login-pin.py): 正常PIN、誤PIN、対象外ユーザー、不正hashを検証。実行: `python3 modules/login-pin/test-check-login-pin.py`。
- [tests/login-pin.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/login-pin.nix): local/SOPS分岐、PAM順序、SSH非変更、型を評価。
