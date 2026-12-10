# Local integration walkthrough

Requirements: Git, Node.js 20+, Python 3, Go 1.22+; Foundry only for contract tests. Public RPC access is optional for the fixture path. Run commands in a local working directory. All repositories are under https://github.com/tryqevanedevs/.

1. Clone Qevane-protocol, Qevane-verifier, Qevane-indexer, Qevane-archive and Qevane-sdk. Run `npm install --ignore-scripts` in Protocol, Verifier and SDK. Their dependencies point to exact Git commits.
2. From Protocol run `node src/cli.js --fixture examples/observation.json > ../capsule.json`.
3. From Verifier run `node src/cli.js ../capsule.json`. A matching digest does not authenticate the fixture.
4. In Archive run `go run . -dir .qevane-data -listen 127.0.0.1:8080`. In a separate shell from the working directory run `curl -H 'Content-Type: application/json' --data-binary @capsule.json http://127.0.0.1:8080/objects`. Retrieve by the returned objectId with `curl http://127.0.0.1:8080/objects/OBJECT_ID`.
5. For an actual RPC observation, run Indexer with a trusted RPC URL and known block range: `python3 indexer.py --rpc URL --start 100 --end 100 > ../observation.json`. In Protocol run `node src/cli.js ../observation.json > ../capsule.json`. This only records an unauthenticated observation.
6. Run the documented tests in each repository. SDK tests compose Protocol and Verifier with a mocked Archive HTTP transport. Do not expose the Archive service publicly without security controls.

This is a reproducible intended local workflow; successful deployment and live cross-service execution have not been established by the repository commits alone.
