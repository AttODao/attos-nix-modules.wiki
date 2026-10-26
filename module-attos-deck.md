# attos-deck

Stream Deck MK.2（USB `0fd9:0080`）を、ホストの負荷・failed unit・Hermes・Forgejo/GitHub・AttOsHoYoDashboard の状態表示と操作に使う常駐サービスです。操作は、許可した systemctl 操作だけを行う root の agent に依頼します。

**Scope:** NixOS のみ。
- deck は system service（`DynamicUser`）として動き、udev で hidraw を `attos-deck-hid` group に渡します（`attos-deck` は DynamicUser が自分で確保する名前なので使いません）。座席（seat）の無いサーバーで使うため、uaccess は使いません。
- agent は socket で起動する system service です。
- Prometheus・node_exporter・firewall・SSH account は利用側で設定します。

## Package

Forgejo release の x86_64 Linux 向け static musl tarball を `attopkgs.attos-deck` として使います（`attos-deck`・`attos-deck-agent`）。
- version・取得URL・hash は、共有 repo の `packages/by-name/at/attos-deck/package.nix` を参照してください。
- `update-packages` が release を更新します。
- source の build と test は、attos-deck repo 自身の CI で実行します。
- 設定・画面・操作の仕様は、[attos-deck の README と docs/design.md](https://git.attodao.cc/AttODao/attos-deck) にあります。

## 公開option

| option | 型 | 既定・意味 |
| --- | --- | --- |
| `modules.attos-deck.enable` | bool | `false`。deck の service・udev rule・`attos-deck-hid` group |
| `modules.attos-deck.settings` | TOML attrset | `{ }`。`config.toml` の内容。host・agent・取得元・home key は利用側が所有 |
| `modules.attos-deck.credentials` | attrs of path | `{ }`。名前 → runtime path。`LoadCredential` で渡す |
| `modules.attos-deck.agent.enable` | bool | `false`。`/run/attos-deck-agent.sock`（`Accept=yes`）と `attos-deck-agent@.service` |
| `modules.attos-deck.agent.socketGroup` | null or str | `null`。agent 有効時は必須。socket に接続できる利用側の既存 group |
| `modules.attos-deck.agent.settings` | TOML attrset | `{ }`。`agent.toml` の内容 |

settings について:
- 共有の既定値へ `lib.recursiveUpdate` で再帰 merge し、list は置換します。
- 共有の既定値:
  - `timezone`: `time.timeZone`
  - `state.dir`: `/var/lib/attos-deck`
  - `ssh.program`: Nix の OpenSSH
  - `ssh.identity`: `/var/lib/attos-deck/id_ed25519`
  - `style.font`: static Noto Sans CJK Bold
- build 時に `attos-deck check-config` で検証します。
- secret は `credentials` で渡し、settings からは `/run/credentials/attos-deck.service/<名前>` で参照します（例: `github.token_file`、`ahd.token_file`。AHDはユーザーが設定画面で発行したscope `run`のAPI token）。

SSH 鍵: deck は初回起動時に state directory へ ed25519 鍵を作り、公開鍵を `journalctl -u attos-deck` に出します。遠隔の agent に使う SSH account へは、この公開鍵を登録します。

agent について:
- 同じ host の deck は、自動で `socketGroup` に入ります。
- `agent.settings` の既定値は、`systemctl`（`systemd.package`）、`restart_failed = true`、`deny = [ "sshd.service" "attos-deck-agent.socket" ]` です。
- `units."<unit>".allow` に、許可する操作（`start`・`stop`・`restart`・`status`）を書きます。
- failed unit の再起動（`restart-failed`）は、その unit が実際に failed の時だけ実行します。
- build 時に `attos-deck-agent check-config` で検証します。

## 利用側が用意するもの

- Prometheus と node_exporter。target には deck の `hosts[].name` と同じ `host` label を付けます。
  - collector は `systemd`（failed unit の表示に使う）。GPU を表示する host は `drm` も有効にします。
- 遠隔の agent を使う host の SSH account。`socketGroup` に所属させ、鍵は強制コマンド付きで登録します。

  ```nix
  users.groups.attos-deck-agent = { };
  users.users.attos-deck = {
    isSystemUser = true;
    group = "attos-deck-agent";
    useDefaultShell = true;
    openssh.authorizedKeys.keys = [
      ''restrict,command="/run/current-system/sw/bin/attos-deck-agent ssh" ssh-ed25519 AAAA... attos-deck@attofort''
    ];
  };
  ```

  sshd の `AllowUsers` と firewall も、利用側で開けます。
- Wake-on-LAN を使う host の NIC 設定と BIOS。

## 設定例

```nix
{
  services.prometheus = {
    enable = true;
    listenAddress = "127.0.0.1";
    globalConfig.scrape_interval = "5s";
    scrapeConfigs = [{
      job_name = "node";
      static_configs = [{ targets = [ "127.0.0.1:9100" ]; labels.host = "attofort"; }];
    }];
  };
  services.prometheus.exporters.node = {
    enable = true;
    listenAddress = "127.0.0.1";
    enabledCollectors = [ "systemd" ];
  };
  users.groups.attos-deck-agent = { };
  modules.attos-deck = {
    enable = true;
    settings = {
      prometheus.url = "http://127.0.0.1:9090";
      agents.attofort.socket = "/run/attos-deck-agent.sock";
      hosts = [{ name = "attofort"; short = "fort"; agent = "attofort"; }];
      hermes.url = "http://10.88.0.13:9119";
      home.keys = [
        { kind = "clock"; }
        # … 15個（行優先）
      ];
    };
    agent = {
      enable = true;
      socketGroup = "attos-deck-agent";
    };
  };
}
```
