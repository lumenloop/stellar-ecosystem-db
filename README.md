# Stellar Ecosystem Database

An open dataset of the projects building on [Stellar](https://stellar.org), as listed on [Lumen Loop](https://lumenloop.com). Lumen Loop generates this repository from its directory, and every export rewrites it.

## What's inside

| Path | What it holds |
|------|---------------|
| `projects/<slug>.yaml` | One file per listed project: **971** projects, **730** of them funded by the Stellar Community Fund. |
| `contracts/<slug>.yaml` | The Soroban contracts of each project that has any. |
| `funding/<program>.yaml` | Every standing record of each program beyond SCF: **92** records, **62** of them linked to a listed project. |
| `SCHEMA.md` | Every field, what it means and its vocabulary. |
| `report.md` | Field coverage, SCF coverage, activity, audits and funding totals. |

## Example

This project is made up; its file has the shape every project file has.

```yaml
title: Example Wallet
type: project
status: operating
page: lumenloop.com/projects/example-wallet
other_names: null
parent: null
description: A self-custody wallet for payments on Stellar.
links:
  website:
    - example.com
  x: []
  github:
    - github.com/example-wallet
  discord: []
  telegram: []
  reddit: []
  medium: []
  youtube: []
  linkedin: []
  farcaster: []
  docs: []
  blog: []
  other: []
  instagram: []
  tiktok: []
  linktree: []
attributes:
  category: Wallets
  tags:
    - Payments
  operating_region:
    - Global
  based_in: Portugal
images: null
mainnet:
  tokens: []
  audits: []
is_scf: true
scf:
  awarded_round:
    - 30
  awarded_total: 50000
  submission_urls:
    - communityfund.stellar.org/submissions/recExample00000001
  total_paid_usd: 50000
funding:
  -
    id: 01a2b3c4-d5e6-7f80-9a1b-2c3d4e5f6a7b
    program: enterprise_fund
    recipient: Example Wallet
    title: Seed investment
    summary: A seed round in a self-custody wallet for Stellar payments.
    track: core
    instrument: equity
    amount_usd: 500000
    undisclosed: false
    announced_on: 2024-05
    standing: active
    acquirer: null
    note: null
    sources:
      - stellar.org/enterprise-fund/portfolio
parts: []
relations: []
```

## Get listed

Open an issue on this repository; the Lumen Loop team reviews every issue by hand. [lumenloop.com/get-listed](https://lumenloop.com/get-listed) sets out what Lumen Loop lists and what to include in the issue.

**NFT, meme and token projects are listed only when they are funded**, by an SCF award or another recognized Stellar funding source.

## Corrections

Ask for a correction through Lumen Loop: open an issue here naming the project, the fix and a source, or, if you manage the project on Lumen Loop, suggest the change on its page. Please don't open a pull request against these files: the repository is generated, so the next export overwrites a direct edit.

## Using the data

Each file is standalone YAML:

```python
import glob, yaml

projects = [yaml.safe_load(open(path)) for path in glob.glob("projects/*.yaml")]
funded = [p for p in projects if p["is_scf"] or p["funding"]]
print(f"{len(funded)} funded projects")
```

## License

See [LICENSE](LICENSE).
