# State Capsule v1

The current browser uses a project-specific canonical JSON format: object keys sorted using JavaScript's default string ordering, arrays preserved, scalar values serialized using JSON.stringify, no insignificant whitespace. Hash UTF-8 bytes with SHA-256, yielding lowercase hexadecimal without a prefix. This is not a claim of RFC 8785 conformance. Use finite JSON numbers and safe integers for blockchain quantities; use strings for larger exact quantities in future schema versions.

Envelope: `payload` (object), `algorithm` (SHA-256), `integrity` (64 hex characters). Payload fields: format `qevane.state-capsule/1`, source (`rpc-observation` or `synthetic-fixture`), block, scope, coverage, and optional fields selected by scope. Set block.authenticated and coverage.chainWitnesses to false for this baseline. Scope is state, code or dependencies in the browser; the Protocol CLI currently constructs state observations only. A chain ID is optional in the current wire format. A digest is not proof of source, finality or completeness. Keep a trusted digest separate if tamper detection against an external commitment is required.

Archive object IDs hash the exact stored JSON bytes, not the canonical payload. The contract accepts the canonical payload digest as bytes32 (prefix with 0x). Never substitute the archive ID for that digest.
