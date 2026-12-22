# Specs

One file per feature: what it must do, as numbered acceptance criteria, each tied to the test that proves it. The
specs are the source of truth for **behaviour**. How to call things stays in `docs.md` and `backend/README.md`;
`PLAN.md` is the historical design record.

| Spec | Feature | Code |
|---|---|---|
| [001](001-setup.md) | KYC, token allowlist, group creation | contract |
| [002](002-membership.md) | Joining and the membership NFT | contract |
| [003](003-quota-payment.md) | Paying a quota | contract |
| [004](004-draw.md) | The draw | contract |
| [005](005-claim.md) | Claiming a prize | contract |
| [006](006-gasless-relay.md) | Gasless relay | backend |
| [007](007-keeper.md) | Draw keeper and storage upkeep | backend |
| [008](008-api-and-onboarding.md) | Reads, onboarding, auth and config | backend |

The specs above were written from the existing code and tests. The frontend has no specs yet: its rules are in
`frontend/AGENTS.md`, and a screen or rule gets a spec when it is next changed.

## Writing one

Copy `_template.md`, take the next number.

- A criterion is one observable behaviour. Its ID (`004.3`) is never reused: strike a removed one through.
- The **Test** column names the test (`file: test name`). `—` means **no test proves it yet**; it is a gap, not a pass.
- A new criterion goes in with a failing test, then code (see `AGENTS.md`).

## Gaps to close

Behaviour the code has and no test asserts, found while writing these specs:

- 001.7: a uri over 200 bytes is refused.
- 002.6: `transfer_from` to a wallet without KYC is refused.
- 003.6: a fee-on-transfer token is rejected (`UnsupportedToken`).
- 005.5: a claim the vault cannot cover is refused.
