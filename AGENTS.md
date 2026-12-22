# AGENTS.md

Verax is a shared attestation registry on EVM chains. This pnpm monorepo holds the contracts, SDK, subgraph, explorer
and demo apps. See [README.md](README.md) for the workspaces and their commands, and [CONTRIBUTING.md](CONTRIBUTING.md)
for the validation per area.

## Workflow

- Branch from `dev` and open pull requests against `dev`, not `main`.
- Use Conventional Commits, with the area as scope: `fix(contracts): ...`.
- Run `pnpm run prettier:write` before you stage: the commit hook runs it too, but does not stage its fixes. The hook
  also runs lint and the contract tests.
- After your last change, run once the validation commands that `CONTRIBUTING.md` lists for the other changed
  workspaces.
- For contract, upgrade and deploy script changes, also run `check:implementations` in `contracts/`. CI runs
  `check:upgradeability` on each network.
- Add dependencies with exact versions. Use a `catalog:` from `pnpm-workspace.yaml` when several workspaces share one.
- Update the workspace README and `doc/content/` when behavior changes.

## Contracts

- `contracts/` and `examples/` use Foundry. Deploy and upgrade scripts use Hardhat.
- The registries are deployed behind upgradeable proxies. Keep the storage layout compatible: append variables, never
  reorder or remove them.
- Write NatSpec for public and external functions, events and errors. Use named imports and custom errors.
- Never run a `deploy*`, `upgrade*` or `publish*` script unless the user asks for it.

## SDK and frontends

- Use viem in the SDK and the frontends. The Hardhat scripts in `contracts/script/` keep ethers.
- Contract address, ABI or event changes also affect `sdk/` and `subgraph/`: update them together.

## Security

- Never commit or log private keys, API keys, or RPC URLs that contain a key. Put them only in an untracked `.env`.
- `contracts/env/.env.<network>` files are tracked templates: never put a secret there.
