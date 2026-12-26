# Biome `--config-path` ignored in a monorepo
> [!NOTE]
> Issue filed here: https://github.com/biomejs/biome/issues/13825
> Upstream PR is here: https://github.com/biomejs/biome/pull/13862

When a package has its own `biome.json`, it replaces the file passed with
`--config-path`.

These bugs affect every 2.x minor since 2.1. They're easier to trigger since
2.6.10, which scans the project by default for its Tailwind rules
(https://github.com/biomejs/biome/pull/13608).

## Layout

```
biome.json                                root: true, noDebugger off (monorepo root)
packages/app/biome.json                   root: false, excludes fixtures/
packages/app/biome.fixtures.json          root: false, lints fixtures/**
packages/app/biome.fixtures-root.json     root: true, lints fixtures/**
packages/app/fixtures/bad.js              debugger;
packages/app/fixtures/nested/biome.json   root: false, linter disabled
packages/app/fixtures/nested/bad.js       debugger;
packages/extends-root/biome.json          root: false, extends "//"
packages/extends-root/index.js            debugger;
shared-server/biome.json                  root: true, linter disabled
shared-server/biome.custom.json           root: true, linter enabled
shared-server/index.js                    debugger;
```

## Reproduce

```sh
npm install
npm run repro       # --config-path=biome.fixtures.json
npm run repro:root  # the same config, with "root": true
```

**Expected:** `fixtures/bad.js` reports `lint/suspicious/noDebugger`.

**Actual:** `Checked 0 files`. `packages/app/biome.json` replaces the supplied
config, and it excludes `fixtures/`.

Editors that set `biome.configurationPath` have the same problem.

## Workaround

```sh
cd packages/app && npx biome lint --skip=tailwind --config-path=biome.fixtures.json fixtures
```

This only works for `biome lint`, and only if you don't use the Tailwind rules or
a project rule such as `noImportCycles`. It doesn't help when the supplied config
sets `"root": true`.

## `"extends": "//"` fails with `--config-path`

> [!NOTE]
> Separate issue: https://github.com/biomejs/biome/issues/13863

```sh
npm run repro:extends
```

**Expected:** nothing is reported, because the monorepo root turns `noDebugger`
off. That's what happens without `--config-path`.

**Actual:** Biome fails with "no project was registered". Before 2.6.10 it ran, but
ignored the root config.

## Editor stops using its `configurationPath` after `biome lint --use-server`

> [!NOTE]
> Separate issue: https://github.com/biomejs/biome/issues/13864

This one doesn't need a monorepo, so open `shared-server/` as its own folder. Its
VS Code settings point `biome.configurationPath` to `biome.custom.json`. The editor
and the terminal must use the same Biome version to share a server.

1. Open `shared-server/index.js` in the editor. `noDebugger` is reported.
2. Run `npm run repro:shared-server` in a terminal.
3. Edit `index.js`.

**Expected:** `noDebugger` is still reported.

**Actual:** it's gone, because the editor now uses `biome.json`.
