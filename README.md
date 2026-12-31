# tape-six-playwright [![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/tape-six-playwright.svg
[npm-url]: https://npmjs.org/package/tape-six-playwright

`tape-six-playwright` is a helper for [tape-six](https://www.npmjs.com/package/tape-six)
to run tests in a headless browser via Playwright. Each test file runs in its own
browser context — a separate page and iframe with isolated cookies and storage —
in a headless engine. Chromium runs by default; Firefox and WebKit are available via
`--browser`.

## Why?

The standard `tape6` runner uses worker threads. `tape6-playwright` launches a headless
browser (Chromium, Firefox, or WebKit) and runs each test file in its own browser context,
giving tests access to real DOM, browser APIs, and the full web platform. Tests can be
`.js`/`.mjs` modules or `.html` files.

## Install

```bash
npm i -D tape-six-playwright
```

A `postinstall` script downloads Playwright's Chromium. npm 12 skips install scripts until you
approve them. There, run `npx playwright install chromium` once. Firefox and
WebKit are optional — add them with `npm run browser:all` (or `npx playwright install
firefox webkit`) when you want to run on those engines.

## Quick start

1. Write tests using [tape-six](https://www.npmjs.com/package/tape-six) that use browser APIs:

```js
import test from 'tape-six';

test('DOM works', t => {
  const el = document.createElement('div');
  el.textContent = 'hello';
  document.body.appendChild(el);
  t.equal(document.body.lastChild.textContent, 'hello', 'element created');
});
```

2. Configure tests in `package.json`:

```json
{
  "scripts": {
    "test": "tape6-playwright --start-server --flags FO"
  },
  "tape6": {
    "browser": ["/tests/test-*.html"],
    "tests": ["/tests/test-*.*js"],
    "importmap": {
      "imports": {
        "tape-six": "/node_modules/tape-six/index.js",
        "tape-six/": "/node_modules/tape-six/src/"
      }
    }
  }
}
```

3. Run:

```bash
npm test
```

## Server

`tape6-playwright` requires `tape6-server` (from `tape-six`) to serve test files to the browser.

- **Auto-start:** use `--start-server` to start a server for the run. It takes the port in the
  server URL, or a free port when that one is taken, and stops when the run ends.
- **Manual:** run `npx tape6-server` in a separate terminal, then run tests without `--start-server`.
- **Custom URL:** use `--server-url URL` (`-u`), or set `TAPE6_SERVER_URL` or `HOST`/`PORT` environment variables.

### HTTP/2

`tape6-server` (tape-six 1.12+) can serve HTTPS with HTTP/2 (HTTP/1.1 is still accepted via
ALPN). Opt in with `--h2`, `TAPE6_PROTOCOL=h2`, or the sticky `tape6.server.protocol`
config — the runner mirrors the server's flag > env > config resolution:

```bash
tape6-playwright --h2 --start-server --flags FO
tape6-playwright -u https://localhost:3000 --flags FO   # external h2 server
```

`--h2` implies an `https:` server URL and is passed through to a self-launched server.
Certificates are handled automatically: browser contexts run with `ignoreHTTPSErrors`, and
the runner's own control requests trust `TAPE6_CERT` when set (e.g. an mkcert certificate),
else the server's cached auto-generated certificate (`node_modules/.cache/tape6/`), else
fall back to relaxed verification scoped to those requests only — never process-wide.

HTTP/1.1 remains the default: h2 means TLS, and a self-signed certificate blocks
service-worker registration even after an interstitial click-through. Opt in per suite for
features that require h2 — e.g. `fetch()` request-body streaming (`duplex: 'half'`), which
Chromium supports over h2/h3 only. The h2 server mode is Node-only; under Bun or Deno the
runner starts the server child with `node` from `PATH`.

## Choosing a browser engine

Tests run on Chromium by default. Select another engine with `--browser` (`-b`) or the
`TAPE6_BROWSER` environment variable — `chromium`, `firefox`, or `webkit` (CLI overrides
env, which overrides the default):

```bash
tape6-playwright --start-server --browser firefox --flags FO
TAPE6_BROWSER=webkit tape6-playwright --start-server --flags FO
```

Only Chromium is installed by `postinstall`. Install the others on demand (a run that
requests a missing or unrunnable engine fails with an install hint):

```bash
npx playwright install firefox webkit   # or: npm run browser:all
# on Linux you may also need: npx playwright install-deps
```

Run several engines with one script each:

```json
{
  "scripts": {
    "test": "tape6-playwright --start-server --flags FO",
    "test:firefox": "tape6-playwright --start-server --browser firefox --flags FO",
    "test:webkit": "tape6-playwright --start-server --browser webkit --flags FO"
  }
}
```

Or fan out over several engines in one invocation with `--browsers` (comma-separated, or
`all`; env `TAPE6_BROWSERS`; overrides `--browser`). Each engine runs the full suite and
prints its own summary, followed by a per-engine verdict; the run fails if any engine fails:

```bash
tape6-playwright --start-server --browsers all --flags FO
tape6-playwright --start-server --browsers chromium,webkit --flags FO
```

```
Browser: chromium
  ♥️   tests: 10, asserts: 24, passed: 24, ...
Browser: firefox
  ♥️   tests: 10, asserts: 24, passed: 24, ...

Browsers: chromium PASS, firefox PASS
```

This is the cheap way to catch cross-engine web-platform gaps (e.g. a Web Streams method
one engine hasn't shipped) that single-engine testing can't see.

## Cross-runtime usage

```json
{
  "scripts": {
    "test": "tape6-playwright --start-server --flags FO",
    "test:bun": "bun run `tape6-playwright --self` --start-server --flags FO",
    "test:deno": "deno run -A `tape6-playwright --self` --start-server --flags FO"
  }
}
```

## Docs

Full documentation is in the **[wiki](https://github.com/uhop/tape-six-playwright/wiki)** &mdash; browse the [index](https://github.com/uhop/tape-six-playwright/wiki/Home), or [search it](https://uhop.github.io/wiki-search/app/?wiki=uhop/tape-six-playwright) by name.
`tape-six` has its own [wiki](https://github.com/uhop/tape-six/wiki).

`tape-six-playwright` uses the same test configuration and CLI conventions as `tape-six`.

### Command-line utilities

- [tape6-playwright](https://github.com/uhop/tape-six-playwright/wiki/Utility-‐-tape6‐playwright) &mdash; the main utility of this package to run browser tests.

## AI agents

If you are an AI coding agent, see [AGENTS.md](./AGENTS.md) for project conventions, commands, and architecture.

LLM-friendly documentation is available:

- [llms.txt](./llms.txt) &mdash; concise reference.
- [llms-full.txt](./llms-full.txt) &mdash; full reference with architecture details.

## Release notes

The most recent releases:

- 1.2.4 _Bug fix: a run no longer passes with a failure in it when a test opens a page that runs tape-six too. Requires tape-six 1.20 or later._
- 1.2.3 _Requires tape-six 1.19 or later, which reports why a broken test file failed. Documented the browser download on npm 12. Updated dependencies._
- 1.2.2 _Adopted tape-six's shared browser-driver kit (requires tape-six 1.15+). Updated dependencies._
- 1.2.1 _Fixed server readiness probing. Updated dependencies._
- 1.2.0 _Added HTTP/2 mode and multi-engine fan-out._
- 1.1.0 _Added browser-engine selection (`--browser chromium|firefox|webkit`). Implemented the terminate protocol. Updated dependencies._
- 1.0.3 _Replaced `process.exit()` with `process.exitCode` to prevent truncated output._
- 1.0.2 _Added `--help`/`-h` and `--version`/`-v` CLI options._
- 1.0.1 _Updated dependencies, added `npm run browser` script, improved workflows._
- 1.0.0 _The first official release._

See the full [release notes](https://github.com/uhop/tape-six-playwright/wiki/Release-notes) for details.
