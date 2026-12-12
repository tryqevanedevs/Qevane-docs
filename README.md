![Qevane Lens](assets/banner.svg)

# Qevane Engineering Documentation

Proof Beyond the Present

## Official token reference

- **Token:** Qevane ($QEVANE)
- **Contract address:** `0x0311ffdbbfcb1df9442f323ea6e7574b85e5a123`
- **Website:** [qevane.com](https://qevane.com)

Project-provided contract address; on-chain deployment and active utility have not been independently verified.

## Developer portal

[![Validate portal](https://github.com/tryqevanedevs/Qevane-docs/actions/workflows/portal.yml/badge.svg?branch=main)](https://github.com/tryqevanedevs/Qevane-docs/actions/workflows/portal.yml)

Static documentation site with searchable navigation, API references, architecture explorer, and a browser-local evidence laboratory. Run `python3 -m http.server 8080` from the root for a local preview, and `npm test` with Node.js 22 for validation.

Intended custom domain: **docs.qevane.com** (Pages and DNS activation pending). See [deployment guide](guides/portal-deployment.md).

## Start here

- [Architecture and boundaries](architecture.md)
- [State Capsule v1 wire format](spec/state-capsule-v1.md)
- [Local integration walkthrough](guides/local-integration.md)
- [Repository map and implementation status](repository-map.md)
- [Local integration and validation](guides/integration-validation.md)

## Runtime engineering expansion

The runtime baseline connects a configured read-only RPC, API, SDK, local Go Archive and checkpointed worker. The [cross-repository integration suite](https://github.com/tryqevanedevs/Qevane-integration/actions) and [Docker Compose validation](https://github.com/tryqevanedevs/Qevane-infra/actions) have passed against a synthetic local fixture. The separate trie inclusion verifier checks a caller-supplied root, not canonical chain identity. The Lens frontend is not yet connected to a deployed backend. No live Elysium RPC, public production deployment or independent chain authentication has been verified.

| Component | Responsibility | Stack |
| :--- | :--- | :--- |
| [**api**](https://github.com/tryqevanedevs/Qevane-api) | Backend API, RPC observations and capsule gateway | Node.js |
| [**node**](https://github.com/tryqevanedevs/Qevane-node) | Checkpointed archive worker | Node.js |
| [**proofs**](https://github.com/tryqevanedevs/Qevane-proofs) | Merkle Patricia trie inclusion against a supplied root | Node.js · ethers |
| [**sync**](https://github.com/tryqevanedevs/Qevane-sync) | Bounded historical backfill and fork detection | Python · SQLite |
| [**infra**](https://github.com/tryqevanedevs/Qevane-infra) | Pinned local multi-service deployment | Docker Compose |
| [**observability**](https://github.com/tryqevanedevs/Qevane-observability) | Health probes, metrics and alert rules | Node.js · Prometheus |
| [**benchmarks**](https://github.com/tryqevanedevs/Qevane-benchmarks) | Bounded HTTP latency and throughput measurements | Node.js |
| [**integration**](https://github.com/tryqevanedevs/Qevane-integration) | Cross-repository synthetic RPC and archive tests | Node.js · Go |

Start with [local deployment](https://github.com/tryqevanedevs/Qevane-infra) or [integration checks](https://github.com/tryqevanedevs/Qevane-integration). Feature and hardening branches are development starting points, not completed feature releases.

## Ecosystem

[lens](https://github.com/tryqevanedevs/qevane-lens) · [core](https://github.com/tryqevanedevs/Qevane-core) · [protocol](https://github.com/tryqevanedevs/Qevane-protocol) · [verifier](https://github.com/tryqevanedevs/Qevane-verifier) · [indexer](https://github.com/tryqevanedevs/Qevane-indexer) · [sdk](https://github.com/tryqevanedevs/Qevane-sdk) · [archive](https://github.com/tryqevanedevs/Qevane-archive) · [contracts](https://github.com/tryqevanedevs/Qevane-contracts) · [docs](https://github.com/tryqevanedevs/Qevane-docs)

This documentation describes the development baseline, not a production network.

Official project domain: [qevane.com](https://qevane.com).
