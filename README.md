# xcore

**Extension Core** — shared infrastructure for Chrome extension + MCP server projects.

`@akaoio/xcore` is an npm package that provides the common foundation used by projects like `reporter` and `socialmcp`: the MCP server, HTTP bridge relay, browser service worker peer loop, tab management, built-in tools (screenshot, DOM, accessibility tree), and esbuild helpers for plugin auto-discovery.

## What it provides

| Entry point | Contents |
|---|---|
| `@akaoio/xcore/server` | `mcpserver`, `schema`, stdio transport, `createbridge`, OCR |
| `@akaoio/xcore/browser` | `startpeer`, `makedispatch`, `findtab`, `exec`, `navigate`, builtins |
| `@akaoio/xcore/build` | `discoverplatforms`, `generatemanifest`, esbuild helpers |

## Architecture

A project built on xcore has two processes:

```
AI Agent (MCP client, stdio)
    ↓
Node.js MCP Server          ← @akaoio/xcore/server
    ↓ HTTP long-poll
HTTP Bridge (localhost)     ← @akaoio/xcore/server (createbridge)
    ↓
Chrome Extension            ← @akaoio/xcore/browser
  Service Worker (peer)
    ↓
Plugin handlers             ← your code
  (one tab per plugin)
```

## Plugin contract

Each plugin is a folder under `src/browser/platform/<name>/` with a `plugin.js` that exports:

```js
export default {
  id:    'myplatform',           // unique kebab-case id
  label: 'My Platform',
  hosts: ['myplatform.com'],     // domains for tab matching + manifest permissions
  url:   'https://myplatform.com',
  background: {
    myaction: async (tab, params) => { /* ... */ }
  }
}
```

Plugin isolation is guaranteed by design:
- Each plugin owns exactly one browser tab, keyed by its `id`
- Every job carries `{ platform, action, params }` — no global action namespace
- Content scripts are generated per-plugin and run only on declared `hosts`
- Build-time validation throws on duplicate plugin IDs

## Installation (dev)

Published to GitHub Packages:

```
# .npmrc
@akaoio:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

```bash
npm install @akaoio/xcore
```

For local development: `npm link` from this repo, then `npm link @akaoio/xcore` in your project.

## Status

Early development. API not yet stable.
