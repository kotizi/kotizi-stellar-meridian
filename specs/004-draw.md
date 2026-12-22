# 004: The draw

## Why

Each round one paying member wins, and nobody can predict or steer who.

## Rules

`request_draw` fixes a drand quicknet round 10 rounds ahead; `settle_draw` verifies its signature on chain. Both are
open to anyone. Eligible shares are those that paid this round and have not won.

## Acceptance criteria

Tests are in `contract/kotizi/src/test.rs`.

| ID | Given / when / then | Test |
|---|---|---|
| 004.1 | No request before the due date (`DrawNotDue`) or with no eligible share (`NoEligibleMembers`) | `draw_cannot_be_requested_before_it_is_due_or_without_payments` |
| 004.2 | Settling needs the round to be out (`DrawTooEarly`) and its valid signature (`InvalidBeacon`), and no signer | `settle_needs_the_round_a_valid_signature_and_no_signer` |
| 004.3 | A draw cannot be settled twice (`NoDrawPending`), and a beacon only decides its own round | `settle_cannot_be_replayed_and_a_beacon_decides_only_its_own_round` |
| 004.4 | The winner depends on the beacon alone | `the_winner_depends_on_the_beacon_alone` |
| 004.5 | Two groups drawing the same round do not share an outcome | `groups_drawing_the_same_round_do_not_share_an_outcome` |
| 004.6 | A pending draw can be requested again only an hour after its round (`DrawNotExpired`) | `a_stalled_draw_can_be_requested_again_only_after_it_expires` |
| 004.7 | Only a share that paid can win, and it wins at most once | `only_paying_cotas_can_win_and_a_cota_wins_once` |
| 004.8 | A partial group draws among those joined and waits for new joiners when none is eligible | `draws_on_a_partial_group_wait_for_new_joiners` |
| 004.9 | After `max_members` rounds the group is completed | `full_group_runs_to_completion_and_every_prize_is_paid_out` |

## Open question

The app only draws once 80% of the taken shares paid (`frontend/AGENTS.md`); the contract and the keeper draw on the
due date with whoever paid. Branch `feat/keeper-only-draw` restricts `request_draw` to the keeper and is not merged.
