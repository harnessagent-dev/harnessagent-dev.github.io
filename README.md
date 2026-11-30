# Harness

Spending money for AI agents, on Robinhood Chain.

An owner opens a pouch for an agent key: a daily budget, a cap per payment, a list of allowed payees and an approval line. Funds stay in the owner's wallet. Each payment inside the rules is pulled at that moment; payments above the line wait for the owner.

- Site: https://harnessagent.tech
- App: https://harnessagent.tech/app.html

- Deploy page: https://harnessagent.tech/deploy.html
- Code, tests and docs: https://github.com/harnessagent-dev/harness

## Contract

HarnessRules on Robinhood Chain (4663): `0x177929C0f8F5a598B3900f92687E88500C887498`

- Verified on Sourcify: https://repo.sourcify.dev/4663/0x177929C0f8F5a598B3900f92687E88500C887498
- Explorer: https://robinhoodchain.blockscout.com/address/0x177929C0f8F5a598B3900f92687E88500C887498
- Token: USDG `0x5fc5360d0400a0fd4f2af552add042d716f1d168`
- Hard cap: 100 USDG per pouch per day
- No admin, no fee, no upgrade. The contract never holds funds: each payment is pulled from the owner's wallet at the moment it passes the rules.

Status: early. No external audit yet. Start small.

This repository is the website. The contract source, the simulation tests and the docs live in [harness](https://github.com/harnessagent-dev/harness).

## License

MIT
