# 005: Claiming a prize

## Why

A winner takes the round's pool, whenever they like, minus the organizer's fee.

## Rules

The prize is `quota × payers of that round`. The fee goes to the admin at claim time.

## Acceptance criteria

Tests are in `contract/kotizi/src/test.rs`.

| ID | Given / when / then | Test |
|---|---|---|
| 005.1 | The winning share's owner gets prize minus fee and the admin gets the fee, in the group's token | `prize_and_fee_are_paid_in_the_groups_own_token` |
| 005.2 | Refused: non-winner, unknown share, anyone but the owner, a second claim | `claim_rules_non_winner_double_claim_and_owner_only` |
| 005.3 | An unclaimed prize never blocks the next draw | `an_unclaimed_prize_never_blocks_the_next_draw` |
| 005.4 | Every prize can be claimed, also after the group completed | `full_group_runs_to_completion_and_every_prize_is_paid_out` |
| 005.5 | A claim the group's vault cannot cover is refused (`InsufficientVault`) | — |

## Note

The frontend does not call `claim_prize`: it shows the credit as reserved for the property.
