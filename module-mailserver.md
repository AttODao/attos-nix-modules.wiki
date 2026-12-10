# mailserver

単独利用は `modules.mailserver.enable = true`。以下の公開service固有入力を共用し、endpoint登録・gatewayを不要にします（localhost既定: 既存mail port）。条件と標準optionでの調整は[localhost単独利用](module-public-services#localhost単独利用)参照。以下のFQDN連携説明は公開record経由の場合です。

simple-nixos-mailserverを使うnative SMTP・IMAP・ManageSieveサーバーのNixOS設定。Home Manager設定はなく、HMユーザーなしでも利用できる。Dockerは不要。

## Packageとバージョン

- upstream moduleは共有flakeの`flake = false` input `nixos-mailserver`（`gitlab:simple-nixos-mailserver/nixos-mailserver`、既定のmainブランチ（nixos-unstable向け）を追い、revとNAR hashは[flake.lock](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/flake.lock)）で固定し、`nixosModules.default`が`./modules`の直後に静的importする。module内で`builtins.fetchTarball`はしない。週次の`update/flake-inputs` PRで進む。upstream moduleのrevision固定とdaemonのpackage version固定は別。

## 設定項目

すべて`modules.public-services."<FQDN>".mailserver`以下。「local」は`enable = true; deploy = true;`かつ`host == networking.hostName`のとき。runtime path型は引用符付きの絶対パス文字列で、Nix path・store内・colon・改行を拒否する。

<!-- attos-options:begin -->
<!-- attos-ci docsがnixosModules.defaultのoption宣言から生成します。直すときはmoduleのdescription・型・既定値を直してください。 -->

| option | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `modules.mailserver.accounts.<name>.aliases` | list of string | `[ ]` | List of additional mail addresses (aliases) that get routed to this account.<br><br>:::{admonition} Catch-all with sending permissions :class: tip Configure `@example.com` to create a catch-all for this domain that also allows sending from all addresses. :::  |
| `modules.mailserver.accounts.<name>.aliasesRegexp` | list of string | `[ ]` | Same as {option}`mailserver.accounts.<name>.aliases` but using PCRE (Perl compatible regex).  |
| `modules.mailserver.accounts.<name>.catchAll` | list of impossible (empty enum) | `[ ]` | For which domains should this account act as a catch all?<br><br>:::{warning} Does not allow sending from all addresses of these domains. Use {option}`mailserver.accounts.<name>.aliases` if that is required. :::  |
| `modules.mailserver.accounts.<name>.hashedPassword` | null or string | `null` | The hashed login password for this account.<br><br>Use `mkpasswd` to create password hashes: ``` nix-shell -p mkpasswd --run 'mkpasswd -s' ```<br><br>:::{note} This is a convenience option, when your threat model allows storing hashed secrets in the world-readable Nix store.<br><br>Passing the hash through {option}`mailserver.accounts.<name>.hashedPasswordFile` allows relying on filesystem discretionary access control as another security boundary. :::  |
| `modules.mailserver.accounts.<name>.hashedPasswordFile` | null or absolute path | `null` | The hashed login password for this account read from a file.<br><br>Use `mkpasswd to create password hashes: ``` nix-shell -p mkpasswd --run 'mkpasswd -s' ```  |
| `modules.mailserver.accounts.<name>.passwordFile` | null or path not in the Nix store | `null` | The plaintext login password for this account read from a file.<br><br>:::{note} The password is hashed before it is passed on to Dovecot. :::  |
| `modules.mailserver.accounts.<name>.quota` | null or string | `null` | The quota limit for this user.<br><br>The value is must use a size format like `500M`, `2G`, `10G`.<br><br>If unset, will fall back to {option}`mailserver.quota.defaults.perUser` if set.  |
| `modules.mailserver.accounts.<name>.sendOnly` | boolean | `false` | Specifies if the account should be a send-only account.<br><br>Emails sent to send-only accounts will be rejected with the reason configured in {option}`mailserver.accounts.<name>.sendOnlyRejectMessage`.  |
| `modules.mailserver.accounts.<name>.sendOnlyRejectMessage` | string | `"This account cannot receive emails."` | The message returned to the sender for a send-only account.<br><br>See {option}`mailserver.accounts.<name>.sendOnly`.  |
| `modules.mailserver.accounts.<name>.sieveScript` | null or strings concatenated with "\n" | `null` | Per-user sieve script.  |
| `modules.mailserver.acme.acceptTerms` | boolean | `false` | Accept ACME terms when configuring the mail DNS-01 certificate. |
| `modules.mailserver.acme.dnsProvider` | null or non-empty string | `null` | Optional DNS-01 provider for the mail hostname certificate; null leaves native ACME configuration untouched. |
| `modules.mailserver.acme.email` | null or non-empty string | `null` | Contact email used when the mail DNS-01 provider is configured. |
| `modules.mailserver.acme.environmentFile` | null or string | `null` | Runtime ACME environment file for the DNS provider, never credential contents. |
| `modules.mailserver.dataDir` | null or string | `null` | Mail data directory containing vmail, index and dkim subdirectories. |
| `modules.mailserver.dkimDomains.<name>.selectors.<name>.keyFile` | null or path not in the Nix store | `null` | Path to an existing DKIM private key file.<br><br>DKIM keys can be generated using `rspamadm dkim_keygen`.<br><br>:::{warning} If the path is valid base64, Rspamd may [interpret] it as base64-encoded key material instead of treating it as a file path. :::<br><br>This option is mutually exclusive with `keyType` and `keyLength`.<br><br>[interpret]: https://github.com/rspamd/rspamd/blob/73b8fe1d6b1d154b0fe1d8d90d217b8f036e44a5/src/plugins/dkim_check.c#L920  |
| `modules.mailserver.dkimDomains.<name>.selectors.<name>.keyLength` | null or signed integer | `null` | The key length used for generating this DKIM key.<br><br>Only applies for RSA keys, Ed25519 keys use a fixed key size.<br><br>This option is mutually exclusive with `keyFile`.  |
| `modules.mailserver.dkimDomains.<name>.selectors.<name>.keyType` | null or one of "rsa", "ed25519" | `null` | The key type used for generating this DKIM keypair.<br><br>:::{warning} Ed25519 DKIM keys are currently not recommended for sole use, as various DKIM validators out there lack support and consider the keypair invalid. :::<br><br>This option is mutually exclusive with `keyFile`.  |
| `modules.mailserver.domains` | null or (list of non-empty string) | `null` | Consumer-owned mail domains; the first is the system domain. |
| `modules.mailserver.enable` | boolean | `false` | Whether to enable shared simple-nixos-mailserver integration. |
| `modules.mailserver.hostname` | string matching the pattern [a-zA-Z0-9]([a-zA-Z0-9.-]*[a-zA-Z0-9])? | `"localhost"` | Hostname advertised by the standalone service; does not register DNS or a proxy route. |
| `modules.mailserver.relayHost` | null or non-empty string | `null` | Optional upstream Postfix relayhost, for example [smtp.example.org]:587. Null sends directly. |
| `modules.mailserver.relayPasswordMap` | null or string | `null` | Runtime Postfix SASL password map; required only when relayHost is supplied. |
| `modules.mailserver.smtpProxyProtocol` | boolean | `false` | Have the shared Traefik send PROXY protocol v2 to the backend SMTP port 25 and make Postfix require it there, so SPF and rspamd see the real client address. Enable only when every connection to the backend port 25 comes through that Traefik. |
| `modules.mailserver.stateVersion` | null or signed integer | `null` | Existing simple-nixos-mailserver stateVersion; the consumer owns migrations. |
| `modules.mailserver.systemName` | non-empty string | `"Mail system"` | Human-readable mail system name. |
| `modules.mailserver.tcpPorts` | list of 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `[ 25 143 465 587 993 4190 ]` | Mail protocol ports forwarded by Traefik; align with any standard mailserver protocol overrides. |
| `modules.public-services.<name>.mailserver.acme.acceptTerms` | boolean | `false` | Accept ACME terms when configuring the mail DNS-01 certificate. |
| `modules.public-services.<name>.mailserver.acme.dnsProvider` | null or non-empty string | `null` | Optional DNS-01 provider for the mail hostname certificate; null leaves native ACME configuration untouched. |
| `modules.public-services.<name>.mailserver.acme.email` | null or non-empty string | `null` | Contact email used when the mail DNS-01 provider is configured. |
| `modules.public-services.<name>.mailserver.acme.environmentFile` | null or string | `null` | Runtime ACME environment file for the DNS provider, never credential contents. |
| `modules.public-services.<name>.mailserver.backendAddress` | null or non-empty string | `null` | Native mail upstream address reachable by Traefik (without a port); required on the gateway when mail forwarding is enabled. |
| `modules.public-services.<name>.mailserver.dataDir` | null or string | `null` | Mail data directory containing vmail, index and dkim subdirectories. |
| `modules.public-services.<name>.mailserver.deploy` | boolean | `true` | Deploy on the owner host when enabled. False explicitly registers an externally managed endpoint without creating local dependencies or units. |
| `modules.public-services.<name>.mailserver.domains` | null or (list of non-empty string) | `null` | Consumer-owned mail domains; the first is the system domain. |
| `modules.public-services.<name>.mailserver.enable` | boolean | `false` | Whether to enable shared simple-nixos-mailserver integration. |
| `modules.public-services.<name>.mailserver.host` | null or non-empty string | `null` | Owner's networking.hostName, required when enabled. Every fleet configuration imports the same registry; only this host deploys the service. |
| `modules.public-services.<name>.mailserver.private` | boolean | `false` | Restrict this service's gateway HTTP/TCP routes to the configured private networks. The hostname is excluded from public CNAMEs only when every enabled service on it is private. |
| `modules.public-services.<name>.mailserver.privateExtraNetworks` | list of non-empty string | `[ ]` | Additional source ranges admitted to this service's private HTTP gateway routes on top of modules.traefik.privateNetworks; requires private = true. Does not change TCP routes. |
| `modules.public-services.<name>.mailserver.relayHost` | null or non-empty string | `null` | Optional upstream Postfix relayhost, for example [smtp.example.org]:587. Null sends directly. |
| `modules.public-services.<name>.mailserver.relayPasswordMap` | null or string | `null` | Runtime Postfix SASL password map; required only when relayHost is supplied. |
| `modules.public-services.<name>.mailserver.smtpProxyProtocol` | boolean | `false` | Have the shared Traefik send PROXY protocol v2 to the backend SMTP port 25 and make Postfix require it there, so SPF and rspamd see the real client address. Enable only when every connection to the backend port 25 comes through that Traefik. |
| `modules.public-services.<name>.mailserver.stateVersion` | null or signed integer | `null` | Existing simple-nixos-mailserver stateVersion; the consumer owns migrations. |
| `modules.public-services.<name>.mailserver.systemName` | non-empty string | `"Mail system"` | Human-readable mail system name. |
| `modules.public-services.<name>.mailserver.tcpPorts` | list of 16 bit unsigned integer; between 0 and 65535 (both inclusive) | `[ 25 143 465 587 993 4190 ]` | Mail protocol ports forwarded by Traefik; align with any standard mailserver protocol overrides. |

<!-- attos-options:end -->

`accounts`・`dkimDomains`は独自schemaのコピーではなく、固定upstreamの標準option型を継承する。代表的なaccount入力は`hashedPasswordFile` / `passwordFile`（各既定null）、`aliases`（文字列list、既定`[]`）、`sendOnly`（bool、既定false）。credential fileは少なくとも一方が必要。upstreamが許すNix pathでもこの共有moduleは拒否する。`hashedPassword`はnull以外を拒否する。[Groupware](module-groupware)併用時は受信accountの`hashedPasswordFile`にbcryptが必須。

標準optionで調整する主な項目:

- `mailserver.{fqdn,systemDomain,systemName,systemContact}`: hostname、先頭domain、`"Mail system"`、`postmaster@<先頭domain>`を`mkDefault`で設定。`sendingFqdn`はupstream既定の`fqdn`に従う。
- `mailserver.listeners.{imap,submission,manageSieve}.enable`: 共有既定true（ManageSieveはupstream既定でimplicit TLS）。その他のprotocolやportはupstream標準optionで設定し、`tcpPorts`も合わせる。
- `mailserver.openFirewall`: 共有既定false。直接公開する場合の`networking.firewall`は利用側。
- `mailserver.storage.path` / `indexDir` / `dkim.keyDirectory`: 共有既定`<dataDir>/vmail` / `index` / `dkim`。owner/group等もupstream標準option。
- `mailserver.x509.useACMEHost`: 選択したregistry FQDNを`mkDefault`で設定。通常代入で別の証明書名へ変更でき、ACME更新unitの`RequiresMountsFor`もこの標準optionの実効値から導出する。DNS provider・runtime env・contact・規約同意は公開`acme`で選択できる。特殊なACME方式はnative optionも使用可能だが、公開APIのある入力をunit上書きで代用しない。
- `services.postfix` / `services.dovecot2` / `services.rspamd`、`systemd.services`はnative設定の調整用。

## 設定例

`stateVersion = 5`は新規構成の例で、既存メールstateの値を無条件に変更しない。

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

利用側のsecret管理で、起動前にaccount hash・DKIM private key・Cloudflare認証envを上記runtime pathへ供給し、読取権限とunit順序を設定する。MX/SPF/DKIM/DMARC・逆引き、送信portの制限、証明書の発行は別途必要。

共有moduleで管理しないメールendpointをgatewayへ登録する例（gatewayの[Traefik](module-traefik)は別途設定）。共有管理するメールOSなら`deploy`を既定trueにし、local入力を含む同じregistryを全OSへ読み込む。別hostであることだけを理由にfalseにしない:

```nix
modules.public-services."mail.example.org".mailserver = {
  enable = true;
  host = "mailhost";
  deploy = false;
  backendAddress = "10.250.0.2";
};
```

## 設定の注意

- 共通registryを全OSでimportし、所有OSだけをlocal deploymentする。他OSの登録や`deploy = false`にはlocal秘密・保存先を要求しない。local deploymentは各OS・サービスごとに1件まで。remote登録は追加可能。FQDNは小文字の有効なDNS label。`private`は同一hostnameの他サービス（Groupware等）と別に指定できる。
- `backendUrl`はこのサービスにない。SMTP/IMAPはHTTP proxyではなくTCP転送で、TLSはnative mailserver側で終端する。Traefikはmail登録間のbackend・port・visibility不一致やlistener衝突を拒否する。
- 保存先は利用側所有。共有tmpfilesはdirectoryを作るが、既存mail/index/DKIMを移行しない。native保存先を上書きしてもtmpfiles・mount条件は`dataDir`由来のため、実効保存先と両方を照合する。`stateVersion`はNixOSの`system.stateVersion`とは別物。
- RspamdのDNSを`127.0.0.1:53`へ向け、`kresd@1.service`への依存を追加する。Knot Resolverは`services.kresd.enable`を`mkDefault true`で有効化する（upstreamは`localDnsResolver`を廃止し、resolverが無いとassertionで止める）。kresdはDNSSECを検証する再帰resolverとして`127.0.0.1`・`::1`の53番で応答する。別resolverを使う場合はfalseにしてDNS設定と依存unitを合わせる。共有`modules.dns`はdnsmasqでありkresdを作らず、同じ`127.0.0.1:53`を取り合うため、同一ホストで`modules.dns.enable = true`とmailserverのlocal配備を併用するとassertionで拒否される（別ホストへ分ける）。
- mailserverを置くホストでは`services.resolved.enable = false`にする（下記「systemd-resolvedとsystemのresolver」）。共有moduleはresolvedを止めないので、利用側のホスト設定で行う。
- optional relayはruntime mapをPostfixへ渡し、SMTP TLSを`encrypt`に固定する。
- upstreamの静的import自体は有効/無効に関係なく存在する。

公開recordの`privateExtraNetworks`はHTTP専用なので、MailserverのTCP allowlistを広げません。private mail TCPはglobalの`modules.traefik.privateNetworks`だけを使います。GroupwareのHTTPに追加許可が必要なら、同じFQDNでも`groupware.privateExtraNetworks`へ指定します（[公開サービスAPI](module-public-services)）。

## systemd-resolvedとsystemのresolver

upstreamの`mail-server/assertions.nix`は、`services.resolved.enable`が有効なmailserverホストで警告「NixOS Mailserver requires a robust, recursive DNSSEC validating DNS」を出す。CIの`.forgejo/known-warnings`へ載せて黙らせず、ホスト側でresolvedを止めて原因を消す。

- resolvedが有効だと`/etc/resolv.conf`はresolvedのstub（`127.0.0.53`、DNSSECを検証しない）になり、NixOSのresolved moduleは`networking.resolvconf.enable = false`にする。kresdが既定で入れる`networking.resolvconf.useLocalResolver`はresolvconf経由で効くため、resolvedがあるとkresdはRspamd専用になり、system（Postfixなど`/etc/resolv.conf`を読むもの）は検証しないstubを使い続ける。
- resolvedを止めると、`/etc/resolv.conf`はresolvconfが書き、kresdを指す（`nameserver 127.0.0.1`、`nameserver ::1`、`options edns0 trust-ad`）。kresdは`127.0.0.1`・`::1`の53番で応答する。`networking.nameservers`は空のままにする。systemd-networkdはlinkの管理に使い続けられるが、resolvedが無いとnetworkの`DNS=`は誰も読まないので外す。`/etc/nsswitch.conf`の`hosts`から`resolve`も外れる。
- 公開DNSに無い内部名や、内部addressで引くべき自分のzoneがある場合は、kresdの`policy.STUB`でそのzoneだけを内部DNSへ検証なしで転送する（`services.kresd.extraConfig`）。公開zoneが署名済みだと、内部の答えはDNSSEC検証に通らないため。
- container: Dockerのuser-defined networkのembedded DNSは、hostのnetwork namespaceからloopbackのkresdへ問い合わせるので、追加設定は要らない。既定の`docker0` bridgeは`/etc/resolv.conf`をcopyし、loopbackのnameserverを除くと公開DNSへfallbackするため、名前解決が必要なcontainerはuser-defined networkに置くか、`--dns`等で明示する。

attoboxの例（[server-nix#178](https://git.attodao.cc/AttODao/server-nix/pulls/178)、`hosts/attobox/network.nix`）: `services.resolved.enable = false`、enp4s0の`DNS=`を削除、`attodao.cc.`をattofortのdnsmasq（`192.168.0.100`）へ`policy.STUB`で転送する。AttOsHoYoDashboardはDockerのuser-defined networkでembedded DNS経由にkresdを使い、container側にDNSを明示しない。`docker0`は使わず、Podmanは無効。これに合わせてserver-nix#178と[attos-nix-modules#224](https://git.attodao.cc/AttODao/attos-nix-modules/pulls/224)が両repoの`.forgejo/known-warnings`からDNSSEC警告の行を外した。

## 実装

- [default.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/mailserver/default.nix): 公開option・固定upstream import。
- [nixos.nix](https://git.attodao.cc/AttODao/attos-nix-modules/src/branch/main/modules/mailserver/nixos.nix): credential検査、native設定、state directory、relay。
