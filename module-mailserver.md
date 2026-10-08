# mailserver

単独利用は `modules.mailserver.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gateway/Swarmを不要にします（localhost既定: 既存mail port）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN/Swarm連携説明は公開record経由の場合です。

simple-nixos-mailserverを使うnative SMTP・IMAP・ManageSieveサーバーのNixOS設定。Home Manager設定はなく、HMユーザーなしでも利用できる。Dockerは不要（[Traefik](module-traefik)をgatewayに使う場合はgateway側のDocker・Swarmが必要）。共有importは[共通設定](Home)、hostname登録は[公開サービス](module-public-services)を参照。

## Packageとバージョン

- upstream moduleはrevision `2c3a8c4e36ab8190010f9f104e48d042cc65b05f`、取得URL `https://gitlab.com/simple-nixos-mailserver/nixos-mailserver/-/archive/2c3a8c4e36ab8190010f9f104e48d042cc65b05f/nixos-mailserver-2c3a8c4e36ab8190010f9f104e48d042cc65b05f.tar.gz`、NAR hash `sha256-jnU8wDRoMIUxuT0AgGYxqPucIf3cOAwWrmB23xarCXI=` で固定し、静的importする。upstream moduleのrevision固定とdaemonのpackage version固定は別。
- Postfix・Dovecot・Rspamd・DNS resolver等は **利用ホストのnixpkgsに依存（共有flakeはnixpkgsを固定しない）**。このmodule用の`attopkgs`やOCI imageはない。
- 執筆時のホスト`<nixpkgs>`（`lib.version = "26.11pre-git"`）での参考評価値: Postfix `3.11.7`、Dovecot `2.4.5`、Rspamd `4.2.0`。利用先への保証値ではなく、標準package overrideがあればそちらを確認する。

```sh
nix-instantiate --eval --strict --json --expr '
  let p = import <nixpkgs> {}; in
  { postfix = p.postfix.version; dovecot = p.dovecot.version;
    rspamd = p.rspamd.version; }'
```

## 設定項目

すべて`modules.public-services."<FQDN>".mailserver`以下。globalな`modules.mailserver.enable`はない。「local」は`enable = true; deploy = true;`かつ`host == networking.hostName`のとき。runtime path型は引用符付きの絶対パス文字列で、Nix path・store内・colon・改行を拒否する。

| 項目 | 型 | 既定値 | 用途・必須条件 |
| --- | --- | --- | --- |
| `enable` | bool | `false` | 登録・有効化 |
| `host` | null または 非空文字列 | `null` | 有効時必須。サービスを所有するOSの`networking.hostName` |
| `deploy` | bool | `true` | `false`は管理外endpoint登録のみ。localの必須入力・unitは不要 |
| `private` | bool | `false` | 公開CNAMEから除外。gatewayでTCP allowlistを適用。直接backendへの通信は別途制限 |
| `domains` | null または 非空文字列のlist | `null` | local必須。list自体も空不可。先頭がsystem domain |
| `backendAddress` | null または 非空文字列 | `null` | Traefik有効時の有効な登録に必要。gatewayから到達するnative backend、portを含めない |
| `tcpPorts` | portのlist | `[ 25 143 465 587 993 4190 ]` | gatewayの転送listener。native protocol設定とは別 |
| `accounts` | null または upstream `mailserver.accounts`の型（account submoduleのattrset） | `null` | local必須。各accountはruntime credential fileを必須とし、inline hashは禁止 |
| `stateVersion` | null または int | `null` | local必須。upstreamの正のstate versionと移行条件も満たすこと |
| `systemName` | 非空文字列 | `"Mail system"` | メールシステムの表示名 |
| `acme.dnsProvider` | null または非空文字列 | `null` | 指定時はmail hostnameのDNS-01証明書を構成。nullでは既存native ACME設定に介入しない |
| `acme.environmentFile` | null またはruntime path文字列 | `null` | dnsProvider指定時に必須。provider認証envの復号済みpath |
| `acme.email` | null または非空文字列 | `null` | DNS-01設定時のcontact。既存ACME defaultも利用可能 |
| `acme.acceptTerms` | bool | `false` | DNS-01設定時の規約同意。利用者が明示する |
| `dataDir` | null または runtime path文字列 | `null` | local必須。`vmail`・`index`・`dkim`のroot |
| `dkimDomains` | null または upstream `mailserver.dkim.domains`の型（domain/selector submoduleのattrset） | `null` | local必須。指定するselectorの`keyFile`はruntime path文字列のみ |
| `relayHost` | null または 非空文字列 | `null` | 任意。例`[smtp.example.org]:587`。nullなら直接送信 |
| `relayPasswordMap` | null または runtime path文字列 | `null` | localで`relayHost != null`の場合に必須。Postfix SASL map入力 |

`accounts`・`dkimDomains`は独自schemaのコピーではなく、固定upstreamの標準option型を継承する。代表的なaccount入力は`hashedPasswordFile` / `passwordFile`（各既定null）、`aliases`（文字列list、既定`[]`）、`sendOnly`（bool、既定false）。credential fileは少なくとも一方が必要。upstreamが許すNix pathでもこの共有moduleは拒否する。`hashedPassword`はnull以外を拒否する。[Groupware](module-groupware)併用時は受信accountの`hashedPasswordFile`にbcryptが必須。

標準optionで調整する主な項目:

- `mailserver.{fqdn,systemDomain,systemName,systemContact,sendingFqdn}`: hostname、先頭domain、`"Mail system"`、`postmaster@<先頭domain>`、hostnameを`mkDefault`で設定。
- `mailserver.{enableImap,enableSubmission,enableManageSieve}`: 共有既定true。その他のprotocolやportはupstream標準optionで設定し、`tcpPorts`も合わせる。
- `mailserver.openFirewall`: 共有既定false。直接公開する場合の`networking.firewall`は利用側。
- `mailserver.storage.path` / `indexDir` / `dkim.keyDirectory`: 共有既定`<dataDir>/vmail` / `index` / `dkim`。owner/group等もupstream標準option。
- `mailserver.x509.useACMEHost`: 選択したregistry FQDNを`mkDefault`で設定。通常代入で別の証明書名へ変更でき、ACME更新unitの`RequiresMountsFor`もこの標準optionの実効値から導出する。DNS provider・runtime env・contact・規約同意は公開`acme`で選択できる。envの復号・供給・権限は利用側で管理する。特殊なACME方式はnative optionも使用可能だが、公開APIのある入力をunit上書きで代用しない。
- `services.postfix` / `services.dovecot2` / `services.rspamd`、`systemd.services`はnative設定の調整用。依存・生成設定との整合を確認する。

## 設定例

[共通設定](Home)のimport済みNixOSホストに追加する例。DNS名・domain・保存先・runtime secretは実環境のものへ変更する。`stateVersion = 5`は新規構成の例で、既存メールstateの値を無条件に変更しない。

```nix
{ ... }:
{
  modules.public-services."mail.example.org".mailserver = {
    enable = true;
    host = "mailhost"; # 所有OSのnetworking.hostName
    domains = [ "example.org" ];
    accounts."alice@example.org" = {
      hashedPasswordFile = "/run/secrets/mail-alice-bcrypt";
      aliases = [ "postmaster@example.org" ];
    };
    stateVersion = 5;
    dataDir = "/srv/mail";
    dkimDomains."example.org".selectors.mail.keyFile =
      "/run/secrets/mail-dkim";
    acme = {
      dnsProvider = "cloudflare";
      environmentFile = "/run/secrets/acme.env";
      email = "ops@example.org";
      acceptTerms = true;
    };
  };
  # 直接公開する場合のみ。backendをgateway経由にするならLAN限定などへ変更。
  networking.firewall.allowedTCPPorts = [ 25 143 465 587 993 4190 ];
}
```

secretの内容は例に含めない。利用側のsecret管理で、起動前にaccount hash・DKIM private key・Cloudflare認証envを上記runtime pathへ供給し、読取権限とunit順序を設定する。MX/SPF/DKIM/DMARC・逆引き、送信portの制限、証明書の発行は別途必要。

共有moduleで管理しないメールendpointをgatewayへ登録する例（gatewayの[Traefik](module-traefik)・[Swarm](module-swarm)は別途設定）。共有管理するメールOSなら`deploy`を既定trueにし、local入力を含む同じregistryを全OSへ読み込む。別hostであることだけを理由にfalseにしない:

```nix
modules.public-services."mail.example.org".mailserver = {
  enable = true;
  host = "mailhost";
  deploy = false;
  backendAddress = "10.250.0.2";
};
```

## 設定の注意

- 共通registryを全OSでimportし、所有OSだけをlocal deploymentする。他OSの登録や`deploy = false`にはlocal秘密・保存先を要求しない。local deploymentは各OS・サービスごとに1件まで。remote登録は追加可能。FQDNは小文字の有効なDNS label。同一hostnameの他サービスとも`private`を一致させる。
- `backendUrl`はこのサービスにない。SMTP/IMAPはHTTP proxyではなくTCP転送で、TLSはnative mailserver側で終端する。Traefikはmail登録間のbackend・port・visibility不一致やlistener衝突を拒否する。
- 保存先は利用側所有。共有tmpfilesはdirectoryを作るが、既存mail/index/DKIMを移行しない。native保存先を上書きしてもtmpfiles・mount条件は`dataDir`由来のため、実効保存先と両方を照合する。upstreamの移行手順、対応nixpkgs release、既存`stateVersion`を確認する。NixOSの`system.stateVersion`とは別物。
- RspamdのDNSを`127.0.0.1:53`へ向け、`kresd@1.service`への依存を追加する。このmoduleはKnot Resolverを有効化しないため、設定例にも既存の`services.kresd`等を保持/用意する。共有`modules.dns`はdnsmasqでありkresdを作らない。別resolverへ変更する場合は、DNS設定と依存unitを両方整合させる。
- optional relayはruntime mapをPostfixへ渡し、SMTP TLSを`encrypt`に固定する。mapにはrelay先に対応する認証情報をsecret管理で用意する。
- 無効時やremote時にlocal unit・保存先・secretは要求しない。ただしupstreamの静的import自体は有効/無効に関係なく存在する。
- 秘密の同一pathでのrotation、certificate更新、backend firewall、NAT、保存先mount、権限は利用側で検証する。評価成功は配信成功や実機起動の保証ではない。

## 実装

- [default.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/mailserver/default.nix): 公開option・固定upstream import。
- [nixos.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/mailserver/nixos.nix): credential検査、native設定、state directory、relay。
- [server-mail.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/server-mail.nix): local/remote、Groupware依存、標準override、inline hash/store key拒否。
- [public-services.nix](https://forgejo.attodao.cc/AttODao/attos-nix-modules/src/branch/main/tests/public-services.nix): gatewayのmail TCP転送。
