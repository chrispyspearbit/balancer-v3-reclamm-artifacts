# Balancer v3 reCLAMM Artifact Pack

This repo is a CLAMM-focused artifact bundle for Balancer v3, centered on the deployment task:

- `20250702-v3-reclamm-pool-v2`

Included:
- Full deployment task snapshot under `deployments/balancer-deployments/v3/tasks/20250702-v3-reclamm-pool-v2/`
- Network outputs for all published chains in that task (`output/*.json`)
- Address indices under `data/`
- Runtime bytecode dumps for Ethereum mainnet reCLAMM contracts under `bytecode/`
- `etherscan_verified/` folders with API raw responses plus fallback ABI/source from deployment build-info
- Upstream code snapshot from `balancer/reclamm` commit `7f33fe215df39cd39144c841266df4cea9b094ab` under `upstream/reclamm/`

Mainnet contracts in this pack:
- `ReClammPoolFactory`: `0xDaa273AeEc06e9CCb7428a77E2abb1E4659B16D2`
- `MockReClammPool`: `0x000aB3853737842bED7Dabe3540E3e5336FE62a6`

Important:
- Etherscan API requests in this environment returned `Missing/Invalid API Key`.
- To populate Etherscan-verified payloads directly, rerun with a valid `ETHERSCAN_API_KEY`.

Useful docs:
- `docs/ADDRESSES_BY_NETWORK.md`
- `docs/ADDRESSES_ALL.md`
- `docs/PROVENANCE.md`
- `docs/WHAT_TO_SCAN.md`
