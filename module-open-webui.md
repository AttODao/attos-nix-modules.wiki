# Open WebUI（Ollama moduleへ統合）

Open WebUIはOllama moduleの一部です。実装・設定項目は[Ollama / Open WebUI](module-ollama)を参照してください。
公開`modules.public-services."<FQDN>".ollama.webui = true;`でWebUIを有効にします。
`enable=true`かつ`webui=false`ではOllamaだけを起動し、既存モデル・UIの保存済みstateを削除しません。
