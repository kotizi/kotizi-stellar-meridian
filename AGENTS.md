# Kotizi on Stellar

Tokenized consórcio (ROSCA) on Stellar/Soroban. **Testnet only, never mainnet.** `contract/`, `backend/`, `frontend/`;
see `README.md`. Frontend work also follows `frontend/AGENTS.md`. Everything in the repo is in English.

## How we work: spec, test, code

1. **Spec first.** A change in behaviour starts in `specs/` (see `specs/README.md`): add or edit an acceptance criterion
   and agree on it before writing code.
2. **Red.** Write the test for that criterion, run it, and see it fail for the expected reason.
3. **Green.** Write the smallest code that makes it pass.
4. **Refactor** with the tests green.
5. **Close the loop.** Put the test's name next to the criterion, in the same change.

A bug fix starts with a test that reproduces the bug. Refactors that change no behaviour need no spec change.

## Checks

| Part | Run from | Commands |
|---|---|---|
| contract | `contract/` | `cargo test`, `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` |
| backend | `backend/` | `npm ci --legacy-peer-deps`, `npm run typecheck`, `npm test` |
| frontend | `frontend/` | `bun install`, `bun run quality`, `bun run build` |

CI (`.github/workflows/ci.yml`) runs the same checks on pull requests and on pushes to `main` and `develop`.

## Branches

`main` is what is demoed. Work happens on `feature/*` or `fix/*` branches cut from `develop`, merged back into `develop`
by pull request; `develop` reaches `main` by pull request. Commits follow Conventional Commits.

## Hard rules

- Never commit or print secret seeds; `keypairs/` and `.env` stay local.
- The contract is not upgradeable: changing its code or stored types means a redeploy and a new `CONTRACT_ID`. Agree on
  contract changes with the team first.
- Ask before deploying, funding accounts or adding a major dependency.
