# Dataset Provenance & Licensing Platform

A blockchain-based dataset provenance and licensing platform with privacy-preserving model training for Ethiopian AI research.

Institutions often cannot share valuable datasets because they must protect sensitive or proprietary data and control how it is used. This platform lets dataset owners publish and license their datasets, and lets researchers train models on them **without ever receiving the raw data**, while every permission and provenance event is recorded in a tamper-evident log.

## What it does

- **Dataset catalogue & licensing** — owners register datasets with descriptions and use conditions; researchers search and review them.
- **Tamper-evident provenance** — dataset fingerprints, license references, approval decisions, and selected training events are recorded on-chain. Raw data, personal records, and keys stay off-chain.
- **Broker model (mutual anonymity)** — the platform sits between the two sides and relays requests and decisions under pseudonyms, so a researcher and a data owner never learn each other's identity.
- **Duplicate prevention** — a dataset whose fingerprint (or key identifying fields) matches one already registered is blocked at submission.
- **Privacy-preserving training** — a Compute-to-Data and Federated Learning (Flower / PyTorch) workflow trains models where the data lives; only model updates and permitted results leave.

## Repositories

| Repository | Purpose |
| --- | --- |
| [web](https://github.com/dataset-provenance-platform/web) | Frontend web application (React / Next.js) |
| [api](https://github.com/dataset-provenance-platform/api) | Backend REST API (Python / FastAPI) |
| [contracts](https://github.com/dataset-provenance-platform/contracts) | Smart contracts (Solidity / Hardhat) |
| [federated-learning](https://github.com/dataset-provenance-platform/federated-learning) | Compute-to-Data + Federated Learning (Flower / PyTorch) |
| [docs](https://github.com/dataset-provenance-platform/docs) | Proposal, SRS, SDS, and evaluation reports |

## Architecture at a glance

```
Researcher / Owner ─▶ web (React/Next.js)
                        │
                        ▼
                     api (FastAPI) ──▶ PostgreSQL (application records)
                        │  │
                        │  └──▶ contracts (Solidity on local/EVM test net) ── provenance & audit
                        ▼
              federated-learning (Flower + PyTorch) ── training without moving data
```

## Status

Academic prototype in progress — a six-month final-year project. It is not a production system: it does not establish legal ownership, does not guarantee complete privacy, and uses no tokens or payments.

## Team

Abel Guta · Derartu Nigatu · Eden Zewdu · Henok Asaye · Hermela Andargie · Lensa Yadesa

**Advisor:** Dr. Elfelious Getachew
**Institution:** School of Information and Technology Engineering, College of Technology and Built Environment, Addis Ababa University
