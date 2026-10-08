# forgejo

単独利用は `modules.forgejo.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 3000（SSH2222））。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

ForgejoとPostgreSQLをDockerコンテナーとして動かすNixOS専用moduleです。Webの公開名・SSHの案内先・SMTP設定と既存データの保存先を利用側から受け取り、Home Managerの設定やログインユーザーの作成は行いません。ローカル配備時は[Docker](module-docker)・[Swarm](module-swarm)を自動有効化します。

共有moduleのimportは[共通設定](Home)、公開名・DNS・gatewayの仕組みは[公開サービス](module-public-services)を参照してください。

## Packageとバージョン

アプリケーションはホストの`pkgs.forgejo`ではなく、次のOCI imageを使用します（標準OCI optionで上書き可能）。

| コンテナー | image（ソースの既定値） | 固定状況 |
| --- | --- | --- |
| `forgejo` | `codeberg.org/forgejo/forgejo:16.0.5@sha256:cf5f5ae6acf2ababca0ee3d255705b83a47f35b25e07fc931d694d60664053fe` | 16.0.5、digest固定 |
| `forgejo-db` | `postgres:14.24@sha256:c2427de38f998489d36de7ca3553db2134872c400f2b08be4b824e5c50e4d619` | 14.24、digest固定 |

ネットワーク作成の`pkgs.docker`等は、利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）。ホストのversionは次のように評価できます。OCI imageのversionとは独立しており、ビルド・実機起動の確認ではありません。

```sh
nix eval --impure --expr '(import <nixpkgs> {}).docker.version'
```

## 設定項目

ローカル配備は`enable && deploy && host == networking.hostName`のときだけです。別hostの登録や`deploy = false`では保存先・secret・ローカル依存を要求しません。各OSは同じ登録をimportし、通常は`deploy = true`のまま所有hostを選びます。`false`は管理外backendの登録用です。HTTP経路は内部の`http://forgejo:3000`で固定され、任意endpoint用の独自optionはありません。gatewayから同じ`traefik` overlay上のbackendに到達できる構成が前提です。
同種OCIサービスの内部名は共通なので、FQDNごとに別hostのbackendを分離する仕組みではありません。

すべて`modules.public-services."<FQDN>".forgejo`以下に指定します。`modules.forgejo.enable`というglobal aliasはありません。

「ローカル必須」は前述のローカル配備条件を満たす設定評価時に必要な値です。`enable = false`または`deploy = false`では要求しません。ただし、指定した値の型・runtime path検査は無効時も適用されます。

| option | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 公開サービス登録を有効化 |
| `deploy` | bool | `true` | 所有hostに配備（既定true）。`false`は登録のみ |
| `private` | bool | `false` | 公開CNAMEから除外し、Traefikでallowlist制限 |
| `host` | null またはnonEmptyStr | `null` | 有効時必須。配備所有者の`networking.hostName` |
| `dataDir` | null または絶対runtime path文字列 | `null` | ローカル必須。`forgejo/`・`postgres/`を含むroot |
| `environmentFile` | null または絶対runtime path文字列 | `null` | ローカル必須。ForgejoとPostgreSQL共用のruntime env |
| `userUid` | null またはunsigned int（0以上） | `null` | ローカル必須。imageへ渡す`USER_UID`。アカウントは作成しない |
| `userGid` | null またはunsigned int（0以上） | `null` | ローカル必須。imageへ渡す`USER_GID`。グループは作成しない |
| `mailAddress` | null またはnonEmptyStr | `null` | ローカル必須。送信者・envelope-from |
| `mailHost` | null またはnonEmptyStr | `null` | ローカル必須。SMTP hostname |
| `sshHost` | null またはnonEmptyStr | `null` | ローカル必須。Forgejoが案内するSSH hostname |
| `sshBindAddress` | null またはnonEmptyStr | `null` | ローカル必須。DockerのSSH公開先ホストIP |

`userUid/userGid`は非負整数です。実際のimage・既存データで使用できる数値を利用側が選びます。hostname/IP/mailの個別optionはnonEmptyStrであり、内容の妥当性を保証するvalidatorではありません。

関連する標準NixOS option:

- `virtualisation.oci-containers.containers.{forgejo,forgejo-db}`の`image`、`environment`、`environmentFiles`、`ports`、`volumes`、`networks`、`dependsOn`、`extraOptions`、`autoRemoveOnStop`。本moduleのこれらの既定値は`mkDefault`なので通常代入で上書きできます。
- `systemd.tmpfiles.settings."10-forgejo".<path>.d.{mode,user,group}`も`mkDefault`です。既存データの権限調整に使用できます。
- `systemd.services.{docker-network-forgejo,docker-forgejo,docker-forgejo-db}`の順序・mount要件、`virtualisation.docker.{dataRoot,autoPrune}`、`networking.firewall`、`services.openssh.ports`など。通常優先度の設定との競合は明示的に解決してください。

## 設定例

[共通設定](Home)の入口をimport済みのNixOS設定です。[Swarm](module-swarm)のroleと役割別入力が前提で、下例はmanagerの必須入力をすべて含みます。IP・UID/GID・保存先は実ホストに合わせて変更してください。Docker/Swarmのenableを重ねて指定する必要はありません。

```nix
{ ... }:
{
  networking.hostName = "server"; # hostと一致させる
  modules.swarm = {
    role = "manager";
    advertiseAddress = "10.250.0.1";
    networkSubnet = "10.251.0.0/24";
    networkGateway = "10.251.0.1";
  };

  modules.public-services."forge.example.org".forgejo = {
    enable = true;
    host = "server";
    dataDir = "/srv/forgejo";
    environmentFile = "/run/secrets/forgejo.env";
    userUid = 1200;
    userGid = 1200;
    mailAddress = "forge@example.org";
    mailHost = "mail.example.org";
    sshHost = "git.example.org";
    sshBindAddress = "10.250.0.1";
  };
}
```

envファイルは利用側のsecret管理から起動前に配置してください。PostgreSQL用`POSTGRES_PASSWORD`とForgejo用`FORGEJO__database__PASSWD`を整合させ、必要なSMTP認証等もruntimeで供給します。秘密の内容はNix式に書きません。Web公開には別途[Traefik](module-traefik)・DNS・証明書を[公開サービス](module-public-services)に従って設定します。このmoduleだけではgatewayを有効化しません。

gatewayで配備なしの登録を行う場合は、保存先・secret・UIDを指定せず、次のようにします。内部backendへのoverlay経路は別途必要です。

```nix
modules.public-services."forge.example.org".forgejo = {
  enable = true;
  host = "app-node";
  deploy = false;
};
```

## 設定の注意

- `dataDir`と`environmentFile`は引用符付き絶対runtime文字列です。Nixパスリテラル、Nix store内、colon、改行を含むpathは拒否します。ファイルの存在・復号・secret producerとの順序・rotation後の再起動は利用側で管理します。
- FQDNは小文字の有効なDNS labelで指定します。無効なhostnameは無効サービスでも拒否されます。同じhostnameの有効サービスはvisibilityを一致させ、HTTP backendは1つにします。同じbackendのpublic/private alias混在も不可です。
- Forgejoのローカル配備は各所有hostで1件まで。remote登録は追加できます。`deploy = false`はlocal unit・保存先・secret・Docker/Swarm依存を作りません。
- 既定で`sshBindAddress:22:22`をDockerが直接publishし、案内portも22です。変更する場合は標準OCI `forgejo.ports`と`forgejo.environment.FORGEJO__server__SSH_PORT`を通常代入で揃えます。SSHはHTTP gatewayのallowlistで保護されません。`private`だけでSSHがprivateになるわけではなく、firewall/NAT・アクセス制限・sshdとのport競合は利用側で確認します。`sshHost`を指定してもそのDNS recordは自動登録されません。
- 保存レイアウトは`${dataDir}/forgejo:/data`と`${dataDir}/postgres:/var/lib/postgresql/data`。rootとForgejo directoryは既定0755/root:root、DBは0700/999:999です。既存データのownership・image内UID・バックアップとDB migrationを別途確認してください。データの削除や移行は行いません。
- SMTPは既定`smtp+starttls`・587、Actionsは有効で既定URLは`https://data.forgejo.org`です。標準OCI environmentで変更可能です。[Actions runner](module-forgejo-actions-runner)は別moduleであり自動配備されません。
- 私設bridge `forgejo`は存在しないときだけ作成します。既存networkは再構成しません。oneshotがactiveでも各コンテナー起動前に実状態を再検査し、pruneで消えたbridgeを再作成します。DockerのautoPruneは共有既定でweeklyです。
- Docker/Swarm依存は通常優先度の`true`代入です。利用側の通常優先度`false`とは競合します。HMユーザーなしでも利用できます。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo/default.nix): 全公開option、singleton検査、tmpfiles、network unit、2つのOCI定義。
- [ensure-network.sh](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo/ensure-network.sh): create-only bridge作成、競合時のinspect再試行。
- [test-ensure-network.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo/test-ensure-network.py)・[test-networks.py](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/forgejo/test-networks.py): fake Dockerで既存・新規・競合作成・失敗を検査（後者はImmich/Karakeepも対象）。
- [tests/public-apps-heavy.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-apps-heavy.nix): image、mount、依存、標準optionの上書き、remote/無効時の分離、singleton等の評価テスト。
- [tests/public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): 共通namespace・gateway制約。

評価・fake CLIテストは、OCI imageのbuild・実データでの起動・外部SMTP/SSH疎通を保証しません。利用側への移行・rebuild・実機適用は別作業です。
