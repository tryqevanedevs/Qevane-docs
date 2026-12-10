# Architecture

```mermaid
flowchart LR
    RPC[Public RPC] --> I[Indexer / Python]
    I -->|JSON observation| P[Protocol / JS]
    C[Core / JS] --> P
    C --> V[Verifier / JS]
    P -->|Capsule JSON| V
    P --> S[SDK / JS]
    V --> S
    S -->|HTTP raw bytes| A[Archive / Go]
    P -. optional digest registration .-> R[Contracts / Solidity]
    L[Lens browser V2.2] -. shared wire format .-> V
```

Core is shared by pinned Git dependencies. Protocol, Verifier and SDK are local Node packages with TypeScript declarations. Indexer emits JSON lines, Archive exposes local HTTP object storage, and Contracts records optional digest commitments. Lens remains unchanged at V2.2; the connection is the common capsule format, not a live backend integration. A registered digest or locally valid hash cannot authenticate blockchain facts.
