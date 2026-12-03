# Node.js & npm

Week 1 · [All Week 1 topics](../README.md) · [Solutions](solutions.md)

Try each problem before you open the solutions. It is done only when it meets every condition.

## 1. Install Node.js LTS and check node -v / npm -v

Install a Node version manager (nvm/fnm/volta), install two Node versions, and make a project auto-switch using `.nvmrc` or `engines`. Explain why teams pin Node versions.

## 2. Create a package.json with npm init

Hand-write a package.json for a library with `type: module`, an `exports` map exposing `.` and `./utils`, a `bin` CLI entry, and `files` so only `dist/` is published. Verify with `npm pack --dry-run`.

## 3. Install a package and add an npm script

Add scripts for `dev`, `build`, `lint`, and a `check` script that runs lint and test in parallel and fails if either fails. Explain ^ vs ~ versions, what package-lock.json guarantees, and when to use `npm ci`.
