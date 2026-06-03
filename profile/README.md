# Pakct

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./Smart-Contract/LICENSE)

**Programmable escrow-backed work agreements on Stellar.**

Pakct is open-source coordination infrastructure built on [Stellar](https://stellar.org)
and [Soroban](https://soroban.stellar.org) smart contracts. It lets people create
structured work agreements called **Pacts**, where funds are locked upfront and
released when work is submitted, reviewed, and approved.

Pakct is not a traditional freelance marketplace. It is a low-level coordination
and settlement primitive that developers, communities, DAOs, and internet-native
teams can build on top of.

No manual settlement guesswork.

---

## Organisation Repositories

| Repository | Description | Language |
|------------|-------------|----------|
| [Frontend](https://github.com/Pakct-ORG/FrontEnd) | Next.js dApp for creating, viewing, accepting, submitting, and managing Pacts | TypeScript |
| [Backend](https://github.com/Pakct-ORG/BackEnd) | API, event indexer, escrow monitoring, settlement synchronization, and read models | TypeScript |
| [Smart-Contract](https://github.com/Pakct-ORG/Smart-Contract) | Soroban smart contract for pact lifecycle, escrow, refunds, disputes, and settlement | Rust |

---

## How It Works

```text
Initiator                    Pakct Contract                 Executor
    |                              |                              |
    |--- create_pact() ----------->|                              |
    |    (metadata, amount,        |                              |
    |     token, deadline)         |                              |
    |--- locks escrow ------------>|                              |
    |                              |<--- accept_pact() -----------|
    |                              |                              |
    |                              |<--- submit_work() -----------|
    |                              |    (proof reference)          |
    |                              |                              |
    |--- approve_completion() ---->|                              |
    |                              |--- releases escrow ---------->|
```

1. **Create** - An initiator creates a Pact with scope, metadata, payout token,
   amount, deadline, optional executor assignment, and optional milestones.
2. **Lock** - The Soroban contract immediately locks the payout amount in escrow.
3. **Accept** - An executor accepts the Pact before the deadline.
4. **Submit** - The executor submits proof of completed work, such as an IPFS
   reference, URL, or metadata URI.
5. **Settle** - The initiator approves the work, and the contract releases escrow
   to the executor. Refund and dispute paths are available for failed or contested
   agreements.

---

## Stellar Deployment

Pakct is currently structured for Stellar/Soroban development and testnet
integration. Public deployed contract IDs are not listed in this workspace yet.

| Contract | Contract ID |
|----------|-------------|
| Pakct Escrow Contract | [CBBOS7DK5NVOFOFP3BDYVJNT4LVRDAHEP2DOLZK7GPEZZ6K27SBUFWYP](https://lab.stellar.org/smart-contracts/contract-explorer?$=network$id=testnet&label=Testnet&horizonUrl=https:////horizon-testnet.stellar.org&rpcUrl=https:////soroban-testnet.stellar.org&passphrase=Test%20SDF%20Network%20/;%20September%202015;&smartContracts$explorer$contractId=CBBOS7DK5NVOFOFP3BDYVJNT4LVRDAHEP2DOLZK7GPEZZ6K27SBUFWYP;;) |


---

## What's in This Project

This workspace ties together the three Pakct sub-projects used to build the full
protocol experience.

### Frontend (`Frontend/`)

A Next.js application for users to interact with Pacts.

Core responsibilities:

- create new Pacts
- connect Stellar wallets
- view pact status, timelines, escrow state, and settlement history
- submit proof of work
- approve completion or request refunds

See [`Frontend/README.md`](./Frontend/README.md) for setup and frontend details.

### Backend (`Backend/`)

An Express, Prisma, PostgreSQL, and Redis service that turns on-chain contract
activity into queryable application data.

Core responsibilities:

- index Soroban contract events
- expose REST APIs for pacts, submissions, escrow, settlements, and indexing
- persist pact read models and participant activity
- run background workers for indexing, settlement sync, escrow monitoring, and
  expired pact handling

See [`Backend/README.md`](./Backend/README.md) for API routes and worker setup.

### Smart Contract (`Smart-Contract/`)

A Soroban smart contract that enforces pact lifecycle and escrow settlement rules.

Core responsibilities:

- create pacts and lock funds upfront
- accept assigned or unassigned pacts
- record work submissions
- release escrow on approval
- refund expired or cancelled pacts
- open disputes with evidence references
- emit indexer-friendly lifecycle events

See [`Smart-Contract/README.md`](./Smart-Contract/README.md) for contract
architecture and lifecycle details.

---

## Repository Structure

```text
.
├── Backend/                 # API, indexer, workers, Prisma schema
├── Frontend/                # Next.js dApp and wallet-facing UI
├── Smart-Contract/          # Soroban contract and Rust tests
```

---

## Getting Started (Local Dev)

### Prerequisites

- [Node.js](https://nodejs.org/) 20+
- [Rust](https://rustup.rs/)
- [Stellar CLI](https://developers.stellar.org/docs/tools/developer-tools/stellar-cli)
- [Docker](https://docs.docker.com/get-docker/) for backend services

### Frontend

```bash
cd Frontend
npm install
npm run dev
```

### Backend

```bash
cd Backend
npm install
cp .env.example .env
npm run prisma:generate
npm run prisma:migrate
npm run dev
```

API base URL:

```text
http://localhost:4000/api/v1
```

### Smart Contract

```bash
cd Smart-Contract
cargo test
```

Build the contract WASM:

```bash
cargo build --target wasm32-unknown-unknown --release
```

---

## Documentation

| Doc | Description |
|-----|-------------|
| [`Frontend/README.md`](./Frontend/README.md) | Frontend product overview and local setup |
| [`Backend/README.md`](./Backend/README.md) | Backend architecture, API routes, workers, and testing |
| [`Smart-Contract/README.md`](./Smart-Contract/README.md) | Contract architecture, lifecycle, storage, events, and security notes |
| [`Frontend/CONTRIBUTING.md`](./Frontend/CONTRIBUTING.md) | Frontend contribution guide |
| [`Backend/CONTRIBUTING.md`](./Backend/CONTRIBUTING.md) | Backend contribution guide |
| [`Smart-Contract/CONTRIBUTING.md`](./Smart-Contract/CONTRIBUTING.md) | Smart contract contribution guide |
---

## Roadmap

- [x] Core Soroban pact lifecycle contract
- [x] Escrow lock, release, refund, and dispute-ready states
- [x] Backend API and Prisma data model
- [x] Event indexing and settlement synchronization foundation
- [x] Next.js pact management interface
- [ ] Connect frontend pact reads to live backend APIs
- [ ] Wire pact creation to wallet signing and Soroban transaction submission
- [ ] Expand backend API integration tests and OpenAPI coverage
- [ ] Add milestone-aware contract settlement
- [ ] Publish deployment addresses and production network docs

---

## Contributing

Pakct welcomes contributions across frontend, backend, smart contracts, testing,
documentation, and protocol design.

Good first areas include:

- frontend API integration
- wallet and transaction UX
- backend event processing
- API tests and OpenAPI docs
- smart contract lifecycle tests
- contributor documentation

Start with the repository-specific contributing guides linked above.

---

## License

MIT - see the license files in the project repositories.

---

## Built on Stellar

Built on [Stellar](https://stellar.org) and [Soroban](https://soroban.stellar.org).
