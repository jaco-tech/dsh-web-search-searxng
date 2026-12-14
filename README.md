# dsh-web-search-searxng

[![dsh-plugin](https://img.shields.io/badge/dsh-plugin-blue)](https://github.com/topics/dsh-plugin)
[![CI/CD](https://github.com/jaco-tech/dsh-web-search-searxng/actions/workflows/ci.yml/badge.svg)](https://github.com/jaco-tech/dsh-web-search-searxng/actions/workflows/ci.yml)

SearXNG-backed search provider plugin for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).

Registers a `WebSearchProvider` into `ctx.web` so that the existing `web_search` model tool routes through your [SearXNG](https://github.com/searxng/searxng) instance. No auth, no API key, no model calls — just a plain HTTP GET against SearXNG's JSON endpoint.

## Install

```bash
npm install @jaco-tech/dsh-web-search-searxng
```

Requires DeepSeek Harness 0.3.0-rc.2. The tested DSH dependency set pins
`@deepseek-ai/dsh-web` and `@deepseek-ai/dsh-settings` exactly at `0.3.0-rc.2`.
`@deepseek-ai/cordis` is the deliberate exception: like the first-party DSH web plugins,
this package declares the compatible patch range `~4.2.0`. A consumer lockfile could in
principle resolve a different 4.2.x cordis patch and create a second framework copy; this
plugin's one-shot install is verified against cordis 4.2.0. Every DSH bump therefore needs
a release of this package with its framework peers re-pinned (`test/peer-pins.test.mjs`
enforces their presence and pin form). Use 0.1.x of this plugin with DSH 0.1.x and 0.2.x
with DSH 0.2.x.

The manifest also declares `engines.dsh: ">=0.3.0-rc.2 <0.3.1-0"`. DSH's app-boot checks
`engines.dsh` first and then ignores `peerDependencies` entirely, so this one range decides
whether DSH loads the plugin: it admits `0.3.0-rc.2` and the later 0.3.0 prereleases through
the 0.3.0 final (`0.3.0-rc.1` and earlier are outside the range), and refuses 0.3.1.x and
later, which needs a new plugin release. The `-0` upper bound is what excludes 0.3.1
prereleases. That range is the DSH loader's compatibility decision only: npm still enforces
the exact `@deepseek-ai/dsh-web` peer in `peerDependencies` independently when installing.

## Configure

### 1. Install the package

```bash
npm install @jaco-tech/dsh-web-search-searxng
```

### 2. Add it to your DSH profile

Edit `~/.dsh/profiles/web/cordis.patch.yml` (create it if it doesn't exist) and add:

```yaml
- insert:
    - id: web-search-searxng
      name: '@jaco-tech/dsh-web-search-searxng'
      config:
        # Required: point at your SearXNG instance
        baseURL: 'http://your-searxng-instance:8888'
        # Optional filters:
        language: 'en'
        categories: 'general'
        timeRange: ''
```

If you have multiple search providers registered, pin `ctx.web` to use this one:

```yaml
- replace:
    - id: web
      config:
        searchProvider: searxng
```

### 3. Restart DSH

Stop your running `dsh` process and start it again:

```bash
npx @deepseek-ai/dsh web
```

The plugin will be loaded automatically. The `web_search` tool in your agent will now use your SearXNG instance.

### 4. (Optional) Configure via the Web UI

Once DSH is running, go to **Settings → Plugins** in the Web UI. You'll see a "web-search-searxng" card where you can edit the `baseURL` and filter settings without editing YAML files.

Every config field is volatile (DSH 0.2 settings model): a change is committed into the running plugin and the next search reads it, without reloading the plugin.

## How it works

This is a [Cordis](https://github.com/cordiverse/cordis) plugin that implements the `WebSearchProvider` interface from `@deepseek-ai/dsh-web`:

```typescript
export const name = "web-search-searxng"
export const inject = ["web"]

export function apply(ctx, config) {
  ctx.web.registerSearchProvider({
    id: "searxng",
    available() { /* URL.canParse(config.baseURL.get()) */ },
    async search(request, signal) {
      // GET /search?q=<query>&format=json
      // maps response to WebSearchResult
    }
  })
}
```

The existing `@deepseek-ai/dsh-tool-web` consumer calls `ctx.web.search()` — your SearXNG instance serves the results automatically.

## Provider interface

| Method | Behavior |
|---|---|
| `available()` | Returns `true` when `baseURL` is a valid URL |
| `search(request, signal?)` | `GET /search` with `q`, `format=json`, optional `language`/`categories`/`time_range` params. Dedupes results by URL. Surfaces `answers` and `infoboxes` as provider-generated answer text. |

## Upstream

This plugin communicates with [SearXNG](https://github.com/searxng/searxng) via its JSON API (`/search?format=json`). SearXNG is a free internet metasearch engine which aggregates results from more than 70 search services. You need a running SearXNG instance to use this plugin.

## Release process

```bash
# Tag and push — the CI workflow builds and publishes to npm automatically
git tag v0.1.0
git push origin v0.1.0
```

Requires the `NPM_TOKEN` secret to be set in the repository.

## Development

```bash
npm install
npm run build
npm test      # hermetic: loads lib/ into a real cordis Context next to dsh-web's ctx.web
```

Verify a one-shot scratch install of DSH plus this package's `npm pack` tarball:

```bash
repo=$PWD
scratch=$(mktemp -d)
tarball=$(npm pack --pack-destination "$scratch" --silent)
printf '%s\n' \
  "{\"private\":true,\"dependencies\":{\"@deepseek-ai/dsh\":\"0.3.0-rc.2\",\"@jaco-tech/dsh-web-search-searxng\":\"file:./$tarball\"}}" \
  > "$scratch/package.json"
(cd "$scratch" && npm install --no-audit --no-fund)
node "$repo/test/installed-tree-identity.mjs" "$scratch"
```

The final check is hermetic (it only reads the installed tree). It requires exactly one
installed copy each of `@deepseek-ai/dsh-web`,
`@deepseek-ai/dsh-settings`, and `@deepseek-ai/cordis`, and requires
`@deepseek-ai/cordis-plugin-group` to be present.

## License

MIT