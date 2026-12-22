# 008: Reads, onboarding, auth and configuration

## Why

The app reads state through the API, and demo users need an account, KYC and test tokens.

## Rules

Auto KYC and the faucet are demo features, off by default. Stellar testnet only. Routes in `backend/README.md`.

## Acceptance criteria

Tests are in `backend/test/`: A = `api.test.ts`, U = `auth.test.ts`.

| ID | Given / when / then | Test |
|---|---|---|
| 008.1 | Group reads answer bigints as strings and bitmaps as index lists; `/v1/me` needs a token | A: `reads` |
| 008.2 | KYC activates the account then approves, is idempotent, and only for the user's wallet | A: `POST /v1/kyc activates the account…`, `is idempotent…` |
| 008.3 | With KYC or the faucet off, the route answers 501 or refuses | A: `answers 501 when automatic KYC is off` |
| 008.4 | The faucet mints in the token's decimals, once a day per wallet | A: `the faucet amount follows the token’s decimals…`, `POST /v1/faucet mints test USDC…` |
| 008.5 | "Draw now" runs the next step or says why there is none | A: `POST /v1/groups/:id/draw` |
| 008.6 | Only verified Privy tokens are accepted; dev auth is refused in production | U: `dev authenticator`, `Privy authenticator wallet cache`, `refuses dev auth in production` |
| 008.7 | Any network but testnet is refused, and no seed is ever echoed | U: `serves Stellar testnet only`, `rejects a malformed seed without ever echoing it` |
