<p align="center">
  <img src="assets/hero-banner.svg" alt="Polyglot Framework Exporter — Multi-Stack Transpiler & Deploy Config Generator" width="100%" />
</p>

# Polyglot Framework Exporter

Stdlib-only Python AST transpiler converting React/JSX UI into Vue, Svelte, Solid, and HTML via CLI, Electron, or browser.

## What It Does

- **Zero-Dependency AST Transpilation**: Parses unified project specs and HTML/JSX/Tailwind markup using Python 3.9+ standard-library modules with zero external Python runtime dependencies.
- **Multi-Framework Code Generation**: Emits project scaffolds across SSR/meta frameworks (`astro`, `nextjs`, `svelte`, `nuxt`, `remix`, `solid`, `qwik`), SPAs and edge runtimes (`vite_react`, `vue`, `angular`, `deno_fresh`, `bun_hono`, `htmx`, `vanilla`), and desktop/native targets (`tauri`, `electron`, `flutter`, `swiftui`).
- **Deployment Manifest Synthesis**: Generates ready-to-use `Dockerfile`, `netlify.toml`, `vercel.json`, `wrangler.jsonc`, and `.github/workflows/deploy.yml` configurations.
- **Deterministic ZIP Bundling**: Packages generated project trees in memory or on disk via `zip_bundler.py`.
- **Multiple Interfaces**: Run via local HTTP workstation (`http://127.0.0.1:8126`), Node/CLI wrapper (`polyglot` / `polyglot-export`), TUI (`bin/polyglot-framework-exporter-tui`), or Electron desktop app (`electron/main.cjs`).

## Tech Stack & Structure

- **Languages & Runtimes**: Python `>=3.9` (stdlib only, `setuptools`), Node.js + Electron (`^34.5.8` devDependency)
- **Deployment**: Static `public/` bundle configured via `netlify.toml`

| Path | Role |
| :--- | :--- |
| `src/polyglot_framework_exporter/transpiler.py` | HTML/Tailwind parser, `ProjectAST`, theme tokens, and component emitters |
| `src/polyglot_framework_exporter/generators/` | Per-framework project scaffold and deployment manifest generators |
| `src/polyglot_framework_exporter/zip_bundler.py` | Deterministic ZIP archive builder and inspector |
| `bin/polyglot.js` | Node CLI entry point (`polyglot`, `polyglot-export`) |
| `bin/polyglot-framework-exporter-tui` | Terminal user interface launcher |
| `electron/main.cjs` | Electron desktop application shell |
| `public/` | Static web UI assets deployed by Netlify |
| `netlify.toml` | Netlify build config (`publish = "public"`), security headers, and SPA rewrite |

## Quickstart

```bash
git clone https://github.com/1nc0gn30/polyglot-framework-exporter.git
cd polyglot-framework-exporter

# Start the local Python HTTP workstation on http://127.0.0.1:8126
npm start
# or directly:
python3 -m polyglot_framework_exporter.cli serve --port 8126
```

To launch the Electron desktop workstation or run the test suite:

```bash
npm install
npm run electron
npm test
```

## Live URL

- **Web Workbench**: [https://polyglot-framework-exporter.netlify.app](https://polyglot-framework-exporter.netlify.app)
- **Zoth Studio v2 Dossier**: [https://zoth.nullai.tech/tools/polyglot-framework-exporter](https://zoth.nullai.tech/tools/polyglot-framework-exporter)

---

Engineered by Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) • [NullAI Platform](https://nullai.tech)
