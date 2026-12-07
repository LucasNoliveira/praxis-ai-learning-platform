# Ambientes

| Ambiente | Slug do artefato | Link | Versão publicada |
|---|---|---|---|
| Produção | `230d1b97-6f2b-44e6-aead-053855330cfc` | https://claude.ai/artifact/5L3JnVe8ZFdALcyKaA9tyq | v1.1.0 |
| Teste | `56658a29-9423-413d-be3a-a0aa89542f42` | https://claude.ai/artifact/BfnFqHnPvw67HcSrVC5kfB | v1.1.0 |

Capacidades declaradas (o teste já tem o `host:playground`; a produção ganha no lançamento da 1.2.0):

```json
{"db": {"rules": [{"path": "", "read": "admin", "write": "owner"}]}, "sample": {}, "mcp": {"servers": [{"server": "Exa", "tools": ["web_search_exa"]}, {"server": "host:playground", "tools": ["list_allowed_directories", "create_directory", "write_file", "directory_tree", "read_multiple_files"]}]}}
```

O servidor `host:playground` é local: roda no Claude Desktop do usuário (`@modelcontextprotocol/server-filesystem` apontado para `C:\\projects\\personal\\playground`).

Ao publicar, atualize a coluna "Versão publicada".
