# Local integration and validation

The engineering hub provides a reproducible cross-repository CI job using pinned source commits. It runs a **synthetic** JSON-RPC fixture server, the actual Python Indexer with SQLite, the current Node SDK (and its pinned Protocol, Verifier and Core packages), and a compiled Go Archive service. The Solidity commitment registry is validated in a separate Foundry workflow.

- [Integration manifest](https://github.com/tryqevanedevs/tryqevanedevs/blob/main/integration/baseline.json)
- [Workflow](https://github.com/tryqevanedevs/tryqevanedevs/actions/workflows/integration.yml)
- [Round-trip assertions](https://github.com/tryqevanedevs/tryqevanedevs/blob/main/integration/roundtrip.js)

## Validation boundaries

The upgraded Core rejects cyclic and sparse JSON data and excessive nesting. Protocol enforces valid scope, timestamp/date consistency and optional chain identity. Verifier rejects malformed scoped objects and optional block fields even when a supplied digest is internally consistent. Indexer bounds RPC responses and optionally requires an expected chain ID. Archive bounds file reads and configures HTTP server timeouts. SDK bounds response streams and checks both object IDs and canonical digests. The contract test suite now checks independence of registrants.

These checks are not a security audit. An RPC observation is unauthenticated; a synthetic fixture must not be represented as an observation from a live chain. No frontend/backend production connection, distributed retention, token utility or contract deployment is established. Consult the workflow run for actual test results.

## Reproducing the integration

Clone the engineering hub and follow the commands in its integration workflow. Use the exact source commits from the manifest. The integration runner binds two local services on ports 18781 and 18782; do not expose them to the internet. A reference capsule and its expected digest are checked against the pipeline output. An independent expected digest is required to detect rehashing of modified content.
