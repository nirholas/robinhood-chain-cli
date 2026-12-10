# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

hood-cli is a command-line tool for Robinhood Chain (mainnet chain ID 4663, testnet 46630). It reads prices, portfolios and memecoin launches with zero config and signs guarded swaps and transfers with an encrypted local wallet. It is built on the `hoodchain` SDK (bundled into `dist/cli.js` at build time) and viem.

- Homepage: https://nirholas.github.io/robinhood-chain-cli/
- Source: https://github.com/nirholas/robinhood-chain-cli
- npm: `hood-cli`, which installs two identical bins, `hood` and `hoodc`. `npx hood-cli <command>` and `npx -y -p hood-cli hood <command>` both work.
- Language: TypeScript (ESM), Node `^22.20.0 || >=24.5.0`
- License: proprietary, all rights reserved (see the LICENSE file)

## Repository layout

- `src/cli.ts`: entry. Parses argv, maps errors to exit codes. `src/program.ts` builds the commander program with the global options (`--json`, `--network`, `--rpc`, `--verbose`, `--yes`, `--acknowledge-eligibility`, `--no-color`).
- `src/commands/`: one file per command: `price`, `stocks`, `coins`, `launches`, `portfolio`, `tx`, `token`, `watch`, `swap`, `transfer`, `faucet`, `deploy-token`, `config`, `init`. Register new ones in `src/program.ts`.
- `src/errors.ts`: `CliError`, the exit codes (0 ok, 1 error, 2 usage, 3 network, 4 guard, 5 not found, 6 wallet) and the mapping from `hoodchain` error names. `src/output.ts` prints errors, JSON and warnings.
- `src/config.ts`: `~/.config/hood/config.json` (or `$HOOD_CONFIG_DIR`). `src/keystore.ts`: AES-256-GCM keystore with scrypt. `src/context.ts`: network, RPC and signer resolution. `src/spend-cap.ts`: the `maxSpendUsd` guard.
- `src/prompt.ts`: the confirm gate. It fails closed with exit code 4 when there is no TTY and no `--yes`.
- `src/ui/`: ANSI and table formatting. `src/generated/erc20.ts` is generated from `contracts/ERC20.sol` by `npm run compile-erc20`; do not hand-edit it.
- `tests/unit/`: offline vitest suites. `scripts/e2e.mjs` runs the built binary against live mainnet data.
- `docs/`: GitHub Pages site (`index.html`, `commands.html`, `sitemap.xml`, `llms.txt`). Each page has a `*.template.html` copy; keep a page and its template identical below the leading comment. `npm run docs:build` does not understand the current templates (see the comment at the top of `docs/index.template.html`), so edit both files directly.
- `plugins/hood-cli/skills/hood-cli/SKILL.md` and `.claude-plugin/marketplace.json`: the Claude Code plugin.

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| build (single file `dist/cli.js`) | `npm run build` |
| test (offline unit suites) | `npm test` |
| typecheck | `npm run typecheck` |
| end-to-end against live mainnet | `npm run e2e` |
| regenerate command docs data | `npm run docs:commands` |

Run `npm test` and `npm run typecheck` before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- Never weaken a guard (confirm prompt, `maxSpendUsd`, Stock Token eligibility) to make a test pass. Add a case to `tests/unit` for any guard you change.
- Every command must support `--json`. Errors go through `CliError` so the exit code and hint are consistent.
- A new flag or command must be reflected in the README command reference and in `docs/commands-data.json`.
- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-chain-cli/issues
- Questions and ideas: https://github.com/nirholas/robinhood-chain-cli/discussions
- Security issues: report privately at https://github.com/nirholas/robinhood-chain-cli/security/advisories/new, never in a public issue.
