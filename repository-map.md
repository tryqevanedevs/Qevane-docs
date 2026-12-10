# Repository map

| Repository | Implemented baseline | Remaining |
| --- | --- | --- |
| Lens | Existing browser V2.2 | Live backend integration |
| Core | Canonical JSON, digest, block parsing | Extended chain adapters |
| Protocol | Block observation capsule builder | State and receipt witnesses |
| Verifier | Local envelope and digest checks | Authenticated header and proof verification |
| Indexer | Read-only RPC and SQLite | Reorg/finality policy and scalable ingestion |
| SDK | Node API and Archive HTTP client | Browser integration and published packages |
| Archive | Local Go content-addressed storage | Authentication, replication and retention commitments |
| Contracts | Sender-specific digest registration | Audit, deployment and settlement design |
| Docs | Architecture, wire format and local guide | Versioned formal specification |

No token, distributed network, proof engine or contract deployment is represented as active by these initial implementations.
