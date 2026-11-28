<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/xone-lockup-on-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/xone-lockup-on-light.svg">
  <img alt="xone.sh" src="assets/xone-lockup-on-light.svg" width="320">
</picture>

**Rust execution client for XDC & Ethereum**

[Website](https://xone.sh) · [Source](https://github.com/xOneSH/xone-rs) · [Docs](https://xone.sh/docs/) · [Benchmarks](https://xone.sh/benchmarks/) · [xbench](https://github.com/xOneSH/xbench) · [X @xone_sh](https://x.com/xone_sh) · [hello@xone.sh](mailto:hello@xone.sh)

</div>

---

## What this is

**xOne** builds **xOneRS**, an execution client written in Rust, together with `xone.sh`, a node manager that installs and runs it. The goal is a second, independently written implementation for XDC Network and for Ethereum, so that networks do not depend on a single client codebase.

> **Early software. Apothem / testnet / dev-chain only. No mainnet claims.**
> Do not run xOne as a validator or masternode, and do not use it for anything that holds real value.

## Try it on a testnet

```bash
curl -fsSL https://xone.sh | bash -s -- apothem
```

Keep the `apothem` argument: without it the installer picks a different network. The installer downloads a pinned release from `dl.xone.sh` and verifies its sha256 checksum. Read the script before you run it: `curl -fsSL https://xone.sh | less`. See the [docs](https://xone.sh/docs/) for options and other commands.

## Status

| | |
|---|---|
| **Current release** | `v0.2.9` (commit `fd9ba240`) |
| **Scope** | Apothem / testnet / dev-chain only. Not for mainnet. |
| **Source** | [xOneSH/xone-rs](https://github.com/xOneSH/xone-rs) (public, AGPL-3.0-or-later) |

### Conformance on v0.2.9

Results for the published `v0.2.9` binary (sha256 `f077af9a…`), run on 28 Nov 2026. Every row names the exact suite. Where a run did not pass fully, the failure is shown.

| Suite | Result | Notes |
|---|---|---|
| Hive `ethereum/rpc-compat` | **325 / 325** | 1 run |
| Hive `ethereum/engine` (engine-api) | **119 / 119** in 4 of 5 runs | The fifth run was **118 / 119**: one case failed on an engine-sync backfill race. The fix is on `main`, not in `v0.2.9`. |
| Hive `ethereum/graphql` | **48 / 52** | **We do not pass all of these.** 4 failures. Two are `eth_estimateGas` search precision, fixed on `main`, not in `v0.2.9`. Two are other cases that also remain open on `main`. |
| EEST state tests (`tests@v21.0.3`) | **0 failures** | Amsterdam 16,907 · Osaka 14,664 · Prague 13,919 · Cancun 11,569. Ethereum rules, via `xone evm statetest`. This is not Hive `consume-engine`. |

These are conformance results on test suites. They are not performance results and they say nothing about mainnet. Benchmark figures, with the run behind each one, are on [xone.sh/benchmarks](https://xone.sh/benchmarks/).

## Source and license

**[xOneRS](https://github.com/xOneSH/xone-rs)** is the public Rust execution client, licensed under **AGPL-3.0-or-later**, with a commercial licence from xOneSH for closed or hosted use. Write to [hello@xone.sh](mailto:hello@xone.sh).

**[xbench](https://github.com/xOneSH/xbench)** is the public, reproducible client-benchmark harness (Apache-2.0). Results are published at [xone.sh/benchmarks](https://xone.sh/benchmarks/).

## Community and security

- **Questions and bug reports:** use the issue templates in our public repositories, or write to [hello@xone.sh](mailto:hello@xone.sh).
- **Security issues:** please do not open a public issue. Follow [SECURITY.md](https://github.com/xOneSH/.github/blob/main/SECURITY.md) and write to hello@xone.sh.
- **Conduct:** see our [Code of Conduct](https://github.com/xOneSH/.github/blob/main/CODE_OF_CONDUCT.md).
- **News:** [@xone_sh on X](https://x.com/xone_sh).

## Other repositories in this organization

- **[xOneSH/xone-rs](https://github.com/xOneSH/xone-rs)** — xOneRS, the Rust execution client (AGPL-3.0-or-later).
- **[xOneSH/xbench](https://github.com/xOneSH/xbench)** — reproducible execution-client benchmarks (Apache-2.0).

The remaining public repositories under `xOneSH` are forks of upstream Ethereum and XDC tooling (test harnesses, specifications, Kubernetes and Docker tooling). Their READMEs and licenses are the upstream projects' own.
