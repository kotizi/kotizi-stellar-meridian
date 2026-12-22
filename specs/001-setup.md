# 001: KYC, token allowlist and group creation

## Why

Only approved people take part, groups only collect tokens the admin trusts, and a group's terms are fixed at creation.

## Rules

`admin` and `kyc_authority` are set at deploy. There is no KYC revocation and no token removal.

## Acceptance criteria

Tests are in `contract/kotizi/src/test.rs`.

| ID | Given / when / then | Test |
|---|---|---|
| 001.1 | Only the KYC authority approves a wallet, and only once (`AlreadyApproved`) | `kyc_approval_is_once_and_authority_only` |
| 001.2 | Only the admin enables a token, once, with at most 18 decimals, up to 8 tokens | `tokens_are_enabled_by_the_admin_only_once_and_with_sane_decimals` |
| 001.3 | Only the admin creates a group; ids are assigned in order | `create_group_validates_and_is_admin_only` |
| 001.4 | A group is created only in an enabled token (`TokenNotSupported`) | `a_group_can_only_be_created_in_an_enabled_token` |
| 001.5 | Refused: quota ≤ 0, members outside 2–64, period 0, fee over 10% | `create_group_validates_and_is_admin_only` |
| 001.6 | Refused: name over 32 bytes | `create_group_validates_and_is_admin_only` |
| 001.7 | Refused: uri over 200 bytes | — |
| 001.8 | Stored entries are extended to the network's maximum TTL | `entries_are_kept_alive_to_the_network_maximum` |
