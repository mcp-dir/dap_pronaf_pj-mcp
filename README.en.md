# DAP Pronaf PJ

### DAP Pronaf PJ for Claude, ChatGPT and AI agents

Looks up the Pronaf eligibility declaration (DAP) of a company from the CNPJ. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `DAP Pronaf PJ`, URL `https://api.mcp.ai/p_dap_pronaf_pj`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=dap_pronaf_pj&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9kYXBfcHJvbmFmX3BqIn0=)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=dap_pronaf_pj&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_dap_pronaf_pj%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_dap_pronaf_pj
```

---

## 1 tool

| Tool | Description |
|---|---|
| `dap_pronaf_pj_consultar` | Consulta a Declaração de Aptidão ao Pronaf (DAP) de uma pessoa jurídica a partir do CNPJ. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_dap_pronaf_pj` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
