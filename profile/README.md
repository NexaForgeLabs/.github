# NexaForge

> Building Stellar savings, allowances and access control — open-source, non-custodial, made for everyday money.

---

## LumenVault — goal-pocket savings + family allowance wallet

Named pockets for rent, school fees and business stock, with targets and lock-until dates. Allowance pockets with per-period caps for family and team. Round-up savings, add-only family support links, emergency unlock with a 24-hour wait, and SEP-24 NGN off-ramp on the roadmap. Non-custodial: your keys stay on your device.

- Live demo: https://teethakingbuilds.github.io/LumenVault/
- Repo: [LumenVault](https://github.com/TeethakingBuilds/LumenVault)

## Keygate — capability-based access control for Soroban

Grant an app or agent a spending card, not your keys: per-payment cap, daily cap, allowlist and expiry enforced on-chain, instant revoke.

| Repo | What it does | Stack |
|---|---|---|
| [keygate-contracts](https://github.com/TeethakingBuilds/keygate-contracts) | Capability registry, policy rules, latching circuit breaker, m-of-n multisig relay | Rust · Soroban |
| [keygate-server](https://github.com/TeethakingBuilds/keygate-server) | Read-only decision service mirroring on-chain capabilities from Soroban events | TypeScript |
| [keygate-client](https://github.com/TeethakingBuilds/keygate-client) | SDK to build contract calls, sign auth entries, and verify a capability before trusting it | TypeScript |
| [keygate-for-agents](https://github.com/TeethakingBuilds/keygate-for-agents) | Capability-guarded x402 agent payments wallet | TypeScript · Soroban |

## Also building

| Repo | What it does | Chain |
|---|---|---|
| [GrantStream](https://github.com/TeethakingBuilds/GrantStream) | On-chain grant milestone disbursement — funders lock funds and release them as grantees hit verifiable milestones | Base |
| [BountyHex](https://github.com/TeethakingBuilds/BountyHex) | Trustless, automated open-source bounty protocol | Stellar |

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
