# NexaForge

> Building Stellar savings, allowances and access control — open-source, non-custodial, made for everyday money.

---

## VEYRA — goal-pocket savings + family allowance wallet

Named pockets for rent, school fees and business stock, with targets and lock-until dates. Allowance pockets with per-period caps for family and team. Round-up savings, add-only family support links, emergency unlock with a 24-hour wait, and SEP-24 NGN off-ramp on the roadmap. Non-custodial: your keys stay on your device.

- Live demo: https://veyra-stellar.vercel.app
- Repo: [VEYRA](https://github.com/NexaForgeLabs/VEYRA)

## Keygate — capability-based access control for Soroban

Grant an app or agent a spending card, not your keys: per-payment cap, daily cap, allowlist and expiry enforced on-chain, instant revoke.

One monorepo: [keygate](https://github.com/NexaForgeLabs/keygate)

| Path | What it does | Stack |
|---|---|---|
| [contracts/](https://github.com/NexaForgeLabs/keygate/tree/main/contracts) | Capability registry, policy rules, latching circuit breaker, m-of-n multisig relay, agent policy | Rust · Soroban |
| [packages/server](https://github.com/NexaForgeLabs/keygate/tree/main/packages/server) | Read-only decision service mirroring on-chain capabilities from Soroban events | TypeScript |
| [packages/client](https://github.com/NexaForgeLabs/keygate/tree/main/packages/client) | SDK to build contract calls, sign auth entries, and verify a capability before trusting it | TypeScript |
| [apps/wallet](https://github.com/NexaForgeLabs/keygate/tree/main/apps/wallet) | Capability-guarded x402 agent payments wallet | TypeScript · Soroban |

## Also building

| Repo | What it does | Chain |
|---|---|---|
| [GrantStream](https://github.com/NexaForgeLabs/GrantStream) | On-chain grant milestone disbursement — funders lock funds and release them as grantees hit verifiable milestones | Base |
| [BountyHex](https://github.com/NexaForgeLabs/BountyHex) | Trustless, automated open-source bounty protocol | Stellar |

---

## Tech stack

```
Rust · Soroban SDK · TypeScript · Node.js · React · Vite
Solidity · Hardhat · ethers.js
Stellar · Base
```

## Open source

We actively participate in:

- **Drips Wave** — open-source funding program
- **Stellar ecosystem** — community contributions

Want to contribute? Pick up any open issue tagged `good first issue` or `help wanted`.

---

## Get in touch

- GitHub: [@teethaking](https://github.com/teethaking)
- Built on Stellar ⭐

Every line of code ships toward a more trustless, open internet.
