# Node.js & npm

Week 1 · [All Week 1 topics](../README.md) · [Problems](problems.md)

**Spoilers below.** Your solution can look different and still be right, if it passes the same checks.

## 1. Install Node.js LTS and check node -v / npm -v

```bash
fnm install 22
fnm install 24
echo "24" > .nvmrc
fnm use                  # picks up .nvmrc
# add `--use-on-cd` to fnm's shell setup to switch automatically
```

Also add `"engines": { "node": ">=24" }` to package.json. Teams pin Node so everyone and CI get the same behavior and native dependencies build the same way.

## 2. Create a package.json with npm init

```json
{
  "name": "@me/mathlib",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": "./dist/index.js",
    "./utils": "./dist/utils.js"
  },
  "bin": { "mathlib": "./dist/cli.js" },
  "files": ["dist"]
}
```

`cli.js` needs `#!/usr/bin/env node` as its first line. With `exports` set, other paths inside the package can no longer be imported.

## 3. Install a package and add an npm script

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "lint": "eslint .",
  "test": "vitest run",
  "check": "run-p lint test"
}
```

`run-p` (from npm-run-all2) runs both in parallel and exits non-zero if either fails; a bare `&` in the shell doesn't reliably report failures. `^1.2.3` allows anything below 2.0.0; `~1.2.3` allows below 1.3.0. The lockfile pins the exact dependency tree; `npm ci` installs exactly that and fails if package.json and the lockfile disagree, so use it in CI.
