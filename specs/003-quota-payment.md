# 003: Paying a quota

## Why

Each round the members who want to be in the draw put their quota into the group's vault.

## Rules

One token per group. The contract holds the funds; each group's share of the balance is tracked in `vault`.

## Acceptance criteria

Tests are in `contract/kotizi/src/test.rs`.

| ID | Given / when / then | Test |
|---|---|---|
| 003.1 | The current NFT owner pays once per round; the quota moves to the contract | `pay_quota_moves_tokens_once_per_round` |
| 003.2 | A second payment in a round (`AlreadyPaid`) or an unknown share (`CotaNotFound`) is refused | `pay_quota_moves_tokens_once_per_round` |
| 003.3 | Without funds the call fails and changes nothing | `pay_quota_fails_without_funds_and_leaves_no_trace` |
| 003.4 | No payment while a draw is pending (`GroupNotOpen`) | `payments_freeze_while_a_draw_is_pending` |
| 003.5 | Groups in different tokens never touch each other's balances | `groups_in_different_tokens_never_touch_each_others_balances` |
| 003.6 | A token that delivers less than the quota is rejected (`UnsupportedToken`) | — |

## Out of scope

Late fees, default handling, collateral.
