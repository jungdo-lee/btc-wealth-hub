# BTC Wealth Hub: Inheritance Trust Vault

A team proof of concept for Bitcoin inheritance. A customer locks native BTC in a self-custodial staking output, and a trust administrator manages an inheritance policy on top of it without holding the customer's keys.

> **This repository contains documentation only.** The source code belongs to a private team project and is not published here. Company names, internal documents, business terms and deployment addresses have been left out on purpose.

## The problem

Bitcoin is hard to pass on. If only the owner holds the keys, heirs can lose access when the owner dies. If a custodian holds them, the owner gives up control while still alive.

This project explores a middle path:

- **Bitcoin script enforces custody.** The BTC sits in a Taproot output whose spending paths are fixed in advance.
- **The trust administrator enforces policy.** It checks triggers, reviews claims and carries out the settlement. In the design, it has no custody before a trigger is met.

## How it works

```mermaid
flowchart TB
  customer["Customer<br/>holds the BTC keys"]
  output["Babylon staking output on Bitcoin<br/>timelock, unbonding and slashing paths"]
  admin["Trust administrator<br/>triggers, claim review, settlement"]
  heirs["Beneficiaries<br/>claim code and verification"]

  customer -->|self-custodial stake| output
  output -->|staking yield| customer
  customer -.->|inheritance policy| admin
  heirs -->|file a claim| admin
  admin -->|start unbonding after approval| output
  admin -->|settle by allocation| heirs
```

1. **Onboard:** the customer passes a KYC step, gets a wallet, stakes BTC and sets up the policy.
2. **Choose a trigger:** a death certificate, a dead-man's switch (missed check-ins) or a fixed date.
3. **Name beneficiaries:** each one gets a share of the estate and a claim code.
4. **Claim:** a beneficiary enters the code and submits verification.
5. **Review and settle:** an operator must approve the claim before settlement can run. One vault can be settled only once.

## Product areas

| Area | What it covers |
|---|---|
| Onboarding | Five-step flow from profile to policy review |
| Vault | Balance, yield, inheritance policy, activity and BTC-backed credit |
| Yield | Trustless Bitcoin Vault (TBV) lifecycle and leverage simulator |
| Claim | Beneficiary lookup, verification and settlement receipt |
| Operations | Portfolio, claim queue, risk, compliance trail and market monitor |
| Developer drawer | Raw API responses, constructed transactions and saved state |

## What is real and what is simulated

Each API response carries a `live`, `cached` or `simulated` source label, and the interface shows it. A cached snapshot is never presented as live data.

| Part | Status |
|---|---|
| Babylon network statistics, finality providers and staking parameters | **Live** testnet data, with a cached fallback |
| Staking transaction | **Real structure**, built with Babylon's staking SDK |
| Staking broadcast | **Real on signet** if the demo wallet is funded; otherwise simulated |
| Unbonding transaction | **Real structure** if the vault has a real staking transaction; not co-signed or broadcast |
| TBV peg-in and refund PSBTs | **Real structure**, built with Babylon's TBV SDK; not broadcast |
| Aave borrow, repay and withdraw transactions | **Real calldata**, unsigned and never sent |
| BTC price | **Live** public market data, with a fallback |
| Leverage returns and strategy yield | **Simulated** from stated assumptions |
| KYC, death verification, policy issuance, credit and payouts | **Simulated** |

## TBV yield module

The yield module models a second use of self-custodied BTC: lock it in a vault, borrow a stablecoin against it, and redeploy the proceeds.

```mermaid
flowchart LR
  A[Deposit] --> B[Open product] --> C[Accrue yield] --> D[Close product] --> E[Recover BTC]
```

The simulator uses a deterministic model. With `n` loops at a per-loop loan-to-value ratio `L`:

```text
leverage          = 1 + L + L^2 + ... + L^n
net APY           = leverage * strategy APY - (leverage - 1) * borrow APR
health factor     = collateral * liquidation threshold / debt
liquidation price = BTC price * effective LTV / liquidation threshold
```

Three risk tiers (conservative, balanced and aggressive) change the loop count and the per-loop LTV. The refund path lets the depositor reclaim BTC after a timelock without help from the vault provider.

## Architecture

```mermaid
flowchart LR
  UI["Next.js interface"] --> API["API routes<br/>validated with Zod"]
  API --> REAL["Protocol layer<br/>Babylon, Bitcoin, Aave"]
  API --> SIM["Simulation layer<br/>KYC, policy, credit, yield"]
  API --> DB[("JSON store")]
  REAL --> NET["Bitcoin signet<br/>Babylon testnet<br/>Ethereum Sepolia"]
```

Real integrations and simulated services live in separate modules. Each simulated module can later be replaced by a production service without redesigning the screens.

**Stack:** TypeScript, Next.js 16, React 19, Tailwind CSS 4, Zustand, Recharts, Zod, OpenAPI, bitcoinjs-lib, viem, and Babylon's staking and TBV SDKs.

## My contribution

This was a team project, and I did not build all of it. My work focused on:

- the TBV yield module: vault lifecycle, API routes, peg-in and refund PSBT integration, and interface
- the leverage model, risk tiers and liquidation thresholds
- unsigned Aave borrow, repay and withdraw transactions
- Korean localization and in-app usage guides across the product

Teammates built the original application, including the staking, inheritance, claims and operations flows.

## Limitations

- It is a single-user demo with no authentication or rate limiting.
- The demo wallet key is generated and kept on the server, for signet use only. A real product would need customer-held wallets or MPC custody.
- Full Babylon delegation is out of scope. It also needs proof of possession, covenant signatures and inclusion proofs.
- Leverage can cause liquidation, and staking carries slashing risk. The demo does not model slashing in payouts.
- A real service would need legal and regulatory review, real identity checks and an audited settlement process.

## Disclaimer

This is a technical proof of concept on test networks. It is not a financial product, an offer or investment advice. Third-party names identify the technologies used and do not imply endorsement or partnership.
