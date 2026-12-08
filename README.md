<div align="center">

# Polyglot Framework Exporter

Convert one HTML/Tailwind spec into typed scaffolds, components, and deploy configs for 13 targets — Python stdlib only.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776AB.svg?style=flat-square)](pyproject.toml)
[![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-green.svg?style=flat-square)](src/polyglot_framework_exporter/__init__.py)
[![Zero Deps](https://img.shields.io/badge/deps-0-lightgrey.svg?style=flat-square)](pyproject.toml)

</div>

| Scaffold generators | Runtime deps | Tests | Default endpoint |
| --- | --- | --- | --- |
| 13 (`src/polyglot_framework_exporter/generators/`) | 0 (stdlib only, `>=3.9`) | 118 (`pytest tests/`) | `http://127.0.0.1:8126` |

## 30-Second Quickstart

```bash
git clone https://github.com/1nc0gn30/polyglot-framework-exporter.git
cd polyglot-framework-exporter
pip install -e ".[dev]"
polyglot-exporter serve --host 127.0.0.1 --port 8126
```

No install? Run from checkout:

```bash
PYTHONPATH=src python3 -m polyglot_framework_exporter.cli serve --port 8126
```

Then open `http://127.0.0.1:8126` and check `/api/health`.

```mermaid
flowchart LR
    A[HTML / Tailwind input] --> B[transpiler.py: parse + tokens]
    B --> C[generators/: 13 targets]
    B --> D[convert: typed component]
    C --> E[deploy_configs.py: Dockerfile, netlify.toml, vercel.json, wrangler.jsonc]
    C --> F[zip_bundler.py: deterministic ZIP]
    C --> G[ui_server.py: 127.0.0.1:8126]
    C --> H[mcp_server.py: stdio tools]
```

## CLI

| Command | Result |
| --- | --- |
| `polyglot-exporter export svelte -n my-app -o ./dist/my-app --typescript --deploy` | Full scaffold + deploy configs in `./dist/my-app` |
| `polyglot-exporter export nextjs -n web-portal -o ./dist/web-portal.zip --zip` | Deterministic ZIP at `./dist/web-portal.zip` |
| `polyglot-exporter convert ./snippet.html --to react --name HeroCard -o HeroCard.tsx` | Typed `react` component in `HeroCard.tsx` |
| `polyglot-exporter deploy-configs astro -n docs-site -o ./dist/deploy` | Manifests in `./dist/deploy` |
| `polyglot-exporter frameworks --json` (`list` alias) | Framework catalog as JSON |
| `polyglot-exporter doctor --json` (`diagnostics`, `platform`) | Host/toolchain diagnostics |
| `polyglot-exporter serve --host 127.0.0.1 --port 8126` | Studio UI + API on port `8126` |
| `polyglot-exporter mcp` | MCP server over stdio (6 tools) |
| `polyglot-exporter test` | Built-in self-verification suite |

Node wrapper (`bin/polyglot.js`, bins `polyglot` / `polyglot-export`): `polyglot web` serves the UI, `polyglot desktop` opens Electron, other args pass through to the Python CLI.

## API

| Method | Endpoint | Returns |
| --- | --- | --- |
| `GET` | `/health`, `/api/health` | Status + version JSON |
| `GET` | `/api/frameworks` | Generator catalog |
| `GET` | `/api/themes` | Theme token presets |
| `GET` | `/api/diagnostics` | Host/runtime diagnostics |
| `POST` | `/api/export` | Generated file tree (`framework`, `name`, `typescript`, `deploy`) |
| `POST` | `/api/convert`, `/api/transpile` | Component source for target framework |
| `GET`/`POST` | `/api/deploy-configs` | Deployment manifests |
| `GET`/`POST` | `/api/download-zip`, `/api/export/zip` | Deterministic `.zip` bundle |

## Test

```bash
python3 -m pytest -q
polyglot-exporter test
```

<details>
<summary>Repository tree</summary>

```text
server.py                          # stdlib production entrypoint (port 8126)
bin/polyglot.js                    # node wrapper: web / desktop / passthrough
electron/main.cjs                  # desktop shell
public/index.html                  # studio UI served by ui_server.py
src/polyglot_framework_exporter/
  cli.py                           # export, convert, deploy-configs, frameworks, serve, mcp, doctor, test
  transpiler.py                    # HTML parser, theme tokens, component emitters
  generators/                      # astro, nextjs, svelte, nuxt, remix, solidstart, qwik,
                                   # vite_react, deno_fresh, bun_hono, htmx, tauri, electron
  deploy_configs.py                # Dockerfile, netlify.toml, vercel.json, wrangler.jsonc
  zip_bundler.py                   # deterministic ZIP builder
  mcp_server.py                    # 6 stdio tools
  ui_server.py                     # loopback API + static server (127.0.0.1:8126)
tests/                             # 13 files, pytest suite
```

</details>

## License

MIT — see [LICENSE](LICENSE). Built by **Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) / [NullAI Platform](https://nullai.tech)**.
