# Biome `--config-path` ignored in a monorepo (regression in 2.6.10)
> [!NOTE]
> Issue filed here: biomejs/biome#13825
> Upstream PR is here: biomejs/biome#13819

When `--config-path` is passed from inside a monorepo package, Biome resolves
the project root up to the monorepo root instead of honoring the supplied file.
The explicit config's `includes` then match nothing, and auto-discovered nested
`biome.json` files override its settings.

## Layout

```
biome.json                                  { "root": true }       (monorepo root)
packages/app/biome.json                      root: false, excludes fixtures/
packages/app/biome.fixtures.json             root: false, lints fixtures/**   <- passed via --config-path
packages/app/fixtures/bad.js                  debugger;
packages/app/fixtures/nested/biome.json       root: false, linter disabled
packages/app/fixtures/nested/bad.js           debugger;
```

## Reproduce

```sh
npm install
npm run repro
# equivalently:
cd packages/app && npx @biomejs/biome@2.6.11 check --config-path=biome.fixtures.json fixtures
```

## Expected

`biome.fixtures.json` is the config for the run. Both `fixtures/bad.js` and
`fixtures/nested/bad.js` report `lint/suspicious/noDebugger` (the nested
`biome.json` that disables the linter must not override the supplied file), and
`biome.fixtures.json` is treated as root even though it sets `"root": false`.

## Actual (2.6.11)

```
Checked 0 files
```

No diagnostics. The `fixtures/**` includes in `biome.fixtures.json` resolve
against the monorepo root rather than `packages/app`, so nothing matches.

## When it broke

Verified by running each published binary against this repro:

| Version        | Result                                   |
| -------------- | ---------------------------------------- |
| 2.6.5 - 2.6.9  | Checks 3 files, both `debugger;` flagged |
| 2.6.10         | Checks 0 files, no diagnostics           |
| 2.6.11         | Checks 0 files, no diagnostics           |

The regression shipped in **2.6.10**.

## Workaround
```sh
cd packages/app && biome lint --skip=tailwind --config-path=biome.fixtures.json fixtures
```

On `2.6.10` and `2.6.11` this checks all the files and flags the issue.

It's just a workaround (caused by biomejs/biome#13608), and only works for me
because I don't use Tailwind. It doens't fix `biome check`, or if i have `noImportCycles`
enabled.