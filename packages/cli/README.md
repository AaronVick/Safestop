# @safestop/cli

Command-line tool for validating, scaffolding, and linting Safestop governance artifacts.

## Install

Not published to npm yet. From the repo root:

```bash
git clone https://github.com/AaronVick/Safestop.git
cd Safestop
npm ci
npm run build
```

Then run via the workspace binary, e.g. `npx safestop validate …`, or `npm link` from `packages/cli`.

## Commands

- **safestop validate &lt;path&gt;** – Validate an artifact against the v1.2 schema. Use `--require-deployable` to fail when not deployable.
- **safestop init &lt;path&gt;** – Create a new artifact template (e.g. `governance.json`).
- **safestop check &lt;path&gt;** – Lint and suggest improvements; exits 1 if invalid or not deployable.

## Example

```bash
safestop init governance.json
# Edit governance.json ...
safestop validate governance.json --require-deployable
```
