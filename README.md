# cyi-box

> **English** | [中文文档](README.zh-CN.md)

Memphis / neo-brutalist personal workbox + admin console. Runs as a **single binary + SQLite**: payment gateway, license/CDK system, AI shared memory with a built-in **MCP server**, server monitoring, database manager, file disk, password vault, bookmark navigation, and a set of developer utilities.

Backend: Go + [fun](https://github.com/chiyilab/fun) single-endpoint RPC + sqlc/SQLite. Frontend: Vue 3 + Vite + Naive UI + ECharts + CodeMirror.

![License](https://img.shields.io/badge/license-MIT-blue)

## Screenshots

| Dashboard | Server monitoring |
|---|---|
| ![dashboard](docs/screenshots/dashboard.png) | ![servers](docs/screenshots/servers.png) |
| **Orders** | **License keys** |
| ![orders](docs/screenshots/pay.png) | ![licenses](docs/screenshots/licenses.png) |
| **Memory** | **Database manager** |
| ![memories](docs/screenshots/memories.png) | ![dbm](docs/screenshots/dbm.png) |

## Feature overview

- **Dashboard**: revenue/order/session KPIs, module grid, 14-day revenue trend (dual-axis amount + count), latest orders and memory activity
- **Payment gateway**: Epay-compatible protocol (`submit.php` / `mapi.php` / `api.php`), merchant PID/Key, products + CDK inventory (locked allocation, bare-hex keys), QR cashier, real-time order status push (`fun.Stream`), async notify retries
- **License system**: project management (each project gets its own `appid`) + batch key generation; public `GET /v1/license` validation — first activation binds the domain, foreign domains rejected, 0 hours = permanent, disabling a project kills all its keys
- **Slider captcha**: Turnstile-style iframe embed (`GET /captcha/widget?sitekey=`), Memphis geometric puzzles generated server-side (answer never leaves the server); `pk_/sk_` key pairs + domain whitelist (Referer check + `frame-ancestors`); widget verifies ±4px tolerance via `POST /v1/captcha/verify` and issues a one-time token (2 min); your backend redeems it with `GET|POST /v1/captcha/check` using the sk; rolling per-IP rate limit (10 puzzles / 30 min) + 5-strike ban
- **Memory / MCP server**: `POST /mcp` Streamable HTTP MCP endpoint (Bearer auth), six tools `memory_save/get/search/list/delete/projects` + `memory://<key>` resources + `save_context` prompt; FTS5 trigram full-text search (matches Chinese substrings); `GET /m/<key>?sig=` HMAC-signed read links; Devin/Codex/Claude share one memory bank
- **Server management**: SSH password/key login (AES-GCM encrypted at rest), live CPU/memory/disk/network monitoring, WebSocket terminal (xterm.js), SFTP file manager
- **Database manager**: MySQL / PostgreSQL / SQLite connections (encrypted passwords), schema-aware CodeMirror SQL completion, Ctrl+Enter execution, JSON/CSV/XLSX import & export
- **File disk**: drag-and-drop upload, timed/permanent share links (`GET /d/<code>` no login needed), download counts
- **Password vault**: AES-GCM encrypted storage, TOTP/otpauth parsing and codes
- **Developer tools**: JSON formatter, timestamp converter, Markdown editor, API debugger (server-side relay bypasses CORS), color picker, image color picker, gradient gallery

## Quick start

Requirements: Go 1.24+ (with `go tool sqlc`), Node 20+.

```bash
make dev      # backend :8890 + frontend :5173 (vite proxies /api to the backend)
```

Open `http://127.0.0.1:5173`, default account `admin / admin123` (auto-created on first boot; override with `CYIBOX_ADMIN_PASSWORD`).

Production build:

```bash
make build    # go build + vite build → backend/cyibox + frontend/dist
```

The `cyibox` single binary runs standalone (database auto-created at `./data/cyibox.db`); serve the frontend `dist` with any static host/reverse proxy and forward the `/api`, `/mcp`, `/m`, `/v1`, `/d` prefixes to the backend.

## Docker Compose (recommended)

```bash
docker compose up -d --build
```

Open `http://<host>:8890` (compose maps `8890:80`; change the left port freely). Single container with nginx (static frontend + reverse proxy) + backend binary; the `/app/data` volume holds SQLite, `vault.key`, and disk files.

```bash
CYIBOX_ADMIN_PASSWORD=<strong-password> docker compose up -d --build   # custom initial admin password
docker compose logs -f                                                # logs
```

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `CYIBOX_PORT` | `8890` | Backend listen port |
| `CYIBOX_DB` | `./data/cyibox.db` | SQLite path (auto-created) |
| `CYIBOX_ADMIN_NAME` | `admin` | Display name (login is password-only) |
| `CYIBOX_ADMIN_PASSWORD` | `admin123` | Initial login password (**change before going live**) |
| `CYIBOX_CORS` | empty | CORS whitelist (comma-separated) |
| `CYIBOX_VAULT_KEY` | `<db dir>/vault.key` | AES-GCM key file (auto-generated) |
| `CYIBOX_DISK_DIR` | `<db dir>/files` | Disk file directory |

## MCP integration (AI memory bank)

Grab the endpoint and token from the "Memory → MCP" page, then configure your client:

```json
{
  "mcpServers": {
    "memory": {
      "url": "http://<your-host>:8890/mcp",
      "transport": "http",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

Tools: `memory_save` (key required, `project/topic` naming) · `memory_get` · `memory_search` (FTS5) · `memory_list` · `memory_projects` · `memory_delete`; resource `memory://<key>`; prompt `save_context`.

## Captcha integration (for your sites)

Create a key pair in the captcha admin page to get a `pk_` site key and `sk_` secret key; optional domain whitelist (comma-separated, supports `*.example.com`, empty = unrestricted).

Embed the iframe and listen for the token:

```html
<iframe src="https://<box-host>/captcha/widget?sitekey=pk_xxx"
        style="border:0;width:304px;height:222px" scrolling="no"></iframe>
<script>
addEventListener('message', e => {
  if (e.origin !== 'https://<box-host>') return
  if (e.data?.type === 'cyi-captcha') /* submit e.data.token with your form */
})
</script>
```

Redeem server-side (one-time token, valid 2 minutes, bound to the issuing key):

```
GET|POST https://<box-host>/v1/captcha/check?secret=sk_xxx&token=ct_xxx
→ {"code":1,"msg":"ok","sitekey":"pk_xxx"}   code=0 means rejected
```

## Development

```bash
make gen            # regenerate sqlc internal/db + TS client (after changing service/DTO/SQL)
make dev            # backend + frontend dev servers with hot reload
make build          # production build
```

## License

MIT
