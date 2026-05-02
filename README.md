# Plant Store — Fern documentation demo

This repository is a **sample documentation site** for a fictional **Plant Store** company, built with [Fern](https://buildwithfern.com/). It includes a styled landing page, Markdown instructions, an OpenAPI-backed **API Reference** tab (with playground environments and examples), and custom CSS and assets.

Use this README to run the project locally, validate the config, and publish the live docs.

---

## Prerequisites

- **Node.js** (v18+ is typically fine; Fern’s docs recommend v22+ for some workflows)
- **npm** (or another way to install global CLI packages)

Install the Fern CLI:

```bash
npm install -g fern-api
```

Confirm the CLI is available:

```bash
fern --version
```

The repo pins a compatible generators/docs version in [`fern/fern.config.json`](fern/fern.config.json) (`version` field). If `fern check` reports a version mismatch, upgrade the CLI (`npm install -g fern-api@latest`) or align `version` with your installed CLI.

---

## Repository layout

| Path | Purpose |
|------|--------|
| [`fern/docs.yml`](fern/docs.yml) | Site config: title, tabs, navigation, colors, navbar, CSS entry, typography |
| [`fern/fern.config.json`](fern/fern.config.json) | Fern organization name and CLI `version` |
| [`fern/generators.yml`](fern/generators.yml) | Generator / API definition wiring |
| [`fern/docs/pages/`](fern/docs/pages/) | MDX pages (e.g. home landing, instructions) |
| [`fern/docs/assets/`](fern/docs/assets/) | CSS, fonts, logos, images |
| [`fern/openapi/`](fern/openapi/) | OpenAPI spec used by the API Reference tab |

---

## Common commands

Run all Fern commands from the **repository root** (the directory that contains the `fern/` folder).

### Validate the project

```bash
fern check
```

Fix any reported errors before publishing.

### Local documentation preview

```bash
fern docs dev
```

Then open the URL the CLI prints (often `http://localhost:3000` or another port if that one is busy).

**Note:** Fern **disables search** in local dev. Doc search (Algolia DocSearch) works on **published** or **preview** URLs, not on `localhost`. See [Preview changes — local development](https://buildwithfern.com/learn/docs/preview-publish/preview-changes#local-development).

### Publish hosted documentation

1. Log in if you have not already:

   ```bash
   fern login
   ```

2. Generate and publish docs (uses the `instances` URL in `docs.yml`):

   ```bash
   fern generate --docs
   ```

This project’s configured host is:

**https://ray-wu-demo.docs.buildwithfern.com**

(Change the subdomain in [`fern/docs.yml`](fern/docs.yml) under `instances.url` and match `organization` in [`fern/fern.config.json`](fern/fern.config.json) if you use your own Fern org.)

Optional **preview** deployment (shareable URL, needs `FERN_TOKEN`):

```bash
fern generate --docs --preview
```

See [Preview changes](https://buildwithfern.com/learn/docs/preview-publish/preview-changes).

---

## Customization quick reference

- **Landing content & frontmatter:** [`fern/docs/pages/landingpage.mdx`](fern/docs/pages/landingpage.mdx)
- **Instructions tab:** [`fern/docs/pages/instructions.mdx`](fern/docs/pages/instructions.mdx)
- **Global styles:** [`fern/docs/assets/main.css`](fern/docs/assets/main.css) (referenced from `docs.yml` `css:`)
- **API surface (endpoints, webhooks, examples):** [`fern/openapi/api.yml`](fern/openapi/api.yml)
- **Search, layout, branding:** [`fern/docs.yml`](fern/docs.yml) — see [Search configuration](https://buildwithfern.com/learn/docs/customization/search) and [Site-level settings](https://buildwithfern.com/learn/docs/configuration/site-level-settings)

---

## Git and hygiene

- A [`.gitignore`](.gitignore) ignores `.DS_Store`, `node_modules/`, and common local env files.
- Do not commit secrets (`.env`, raw API tokens). Use `fern token` / CI secrets for automation.

---

## Need help?

- [Fern documentation](https://buildwithfern.com/learn/docs/getting-started/overview)
- [Fern CLI reference](https://buildwithfern.com/learn/cli-api-reference/cli-reference/overview)
