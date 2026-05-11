# Onvo Proof Ledger

Solana proof ledger module for Onvo AI evidence bundle verification.

This repository is scoped specifically for the Solana Frontier / Colosseum hackathon. It does not contain the proprietary Onvo AI production runtime, customer integrations, internal infrastructure, secrets, or private company data.

## What This Builds

Onvo AI helps company teams ask operational questions across internal sources such as docs, tasks, logs, code, configs, and work-management tools. The broader Onvo runtime remains proprietary.

This hackathon module focuses on one open component: a tamper-evident proof ledger for AI work.

The intended flow:

1. Produce an AI answer with an evidence bundle.
2. Keep private evidence off-chain.
3. Hash the answer and evidence bundle locally.
4. Anchor the hash on Solana devnet.
5. Verify later that the answer/evidence bundle has not changed.

## Why Solana

AI operators will only be trusted in serious company workflows if their outputs are evidence-backed and auditable. Solana provides a low-cost public verification layer where proof records can be anchored without exposing private company data.

## Scope

Included here:

- proof-bundle hashing
- Solana devnet proof anchoring
- proof verification
- sample sanitized evidence data
- small demo flow for judges

Not included here:

- production Onvo AI source code
- customer data
- internal prompts
- private integrations
- credentials or secrets
- proprietary infrastructure

