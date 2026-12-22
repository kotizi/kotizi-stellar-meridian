# 006: Gasless relay

## Why

Members hold no XLM: the sponsor pays, and must never be made to pay for or authorize anything else.

## Rules

Two steps: `POST /v1/tx/prepare`, the wallet signs the authorization payloads, `POST /v1/tx/relay`. Only `join_group`,
`pay_quota` and `claim_prize`. Details in `backend/README.md`.

## Acceptance criteria

Tests are in `backend/test/`: S = `relay-service.test.ts`, V = `relay-validate.test.ts`, T = `trustline.test.ts`.

| ID | Given / when / then | Test |
|---|---|---|
| 006.1 | A prepared call is signed by the user's wallet and relayed with the sponsor as source | S: `prepares a payload for the user’s wallet and relays it with the sponsor as source` |
| 006.2 | The sponsor is never an authorizer, an operation source or a spender | V: `relay validation: the sponsor can never be used as an authority or a spender` |
| 006.3 | Only the three sponsored calls on the Kotizi contract, well formed and authorized | V: `relay validation: only the sponsored calls` |
| 006.4 | The only sub-call is the group token's quota transfer from the signer to the contract | V: `relay validation: sub-invocations` |
| 006.5 | A fee above the limit or a memo is refused | V: `rejects a fee above the limit and a memo` |
| 006.6 | A tampered transaction, or a fee that grew since prepare, is not paid | S: `re-validates the XDR…`, `checks again what the fresh simulation produced…` |
| 006.7 | Wrong, malformed or expired signatures are refused | S: `rejects a signature that is not the wallet’s…`, `rejects a signature over another payload…`, `rejects an expired or far-future authorization` |
| 006.8 | Per-user daily limit and sponsor reserve are enforced | S: `enforces the per-user daily limit and the sponsor reserve` |
| 006.9 | A wallet without an account is told to activate; a missing trustline answers `missing_trustline` | S: `asks for activation…`; T: `answers 422 missing_trustline…` |
