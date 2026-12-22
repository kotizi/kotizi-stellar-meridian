# 002: Joining and the membership NFT

## Why

A seat in a group is a transferable asset: whoever holds it pays and is paid.

## Rules

Token id is `(group_id << 8) | index`. Joining is allowed until the group is full, also after rounds have run. There is
no burn.

## Acceptance criteria

Tests are in `contract/kotizi/src/test.rs`.

| ID | Given / when / then | Test |
|---|---|---|
| 002.1 | A KYC-approved member who signs gets the next index and its NFT | `join_mints_the_nft_in_order_and_needs_kyc` |
| 002.2 | A wallet without KYC cannot join (`NotKyc`) | `join_mints_the_nft_in_order_and_needs_kyc` |
| 002.3 | A full group (`GroupFull`) or unknown group (`GroupNotFound`) refuses a join | `join_rejects_a_full_group_and_unknown_group` |
| 002.4 | After a transfer, the right to pay and claim belongs to the new owner only | `only_the_current_nft_owner_can_pay_and_rights_follow_the_nft` |
| 002.5 | `transfer` to a wallet without KYC is refused | `nft_transfer_requires_a_kyc_recipient` |
| 002.6 | `transfer_from` to a wallet without KYC is refused | — |

## Out of scope

Marketplace, resale offers and bids.
