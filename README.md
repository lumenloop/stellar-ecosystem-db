# Stellar Ecosystem Database

An open dataset of the projects building on [Stellar](https://stellar.org), as listed on [Lumen Loop](https://lumenloop.com). Lumen Loop generates this repository from its directory, and every export rewrites it. Each project's page on Lumen Loop, and the Lumen Loop API, carry more detail than these files.

## What's inside

| Path | What it holds |
|------|---------------|
| `projects/<slug>.yaml` | One file per listed project: **1007** projects, **751** of them funded by the Stellar Community Fund. |
| `contracts/<slug>.yaml` | The Soroban contracts of each project that has any. |
| `SCHEMA.md` | Every field, what it means and its vocabulary. |
| `report.md` | Counts by type, status and category, field coverage, funding by program, audits and activity. |

## Example

This project is made up; its file has the shape every project file has.

```yaml
slug: example-wallet
name: Example Wallet
type: project
category: Wallets
tags:
  - Payments
status: operating
based_in: Portugal
regions:
  - Global
description: A self-custody wallet for payments on Stellar.
tagline: Self-custody wallet for payments
page: https://lumenloop.com/projects/example-wallet
logo: https://lumenloop.com/projects/example-wallet/logo
links:
  website:
    - https://example.com
  github:
    - https://github.com/example-wallet
funding:
  -
    program: SCF
    rounds:
      - 'SCF #30'
    amount_usd: 50000
    link: https://lumenloop.com/projects/example-wallet
  -
    program: Stellar Enterprise Fund
    track: Core
    date: 2024-05
    amount_usd: 500000
    link: https://stellar.org/enterprise-fund/portfolio
related:
  -
    project: example-labs
    relation: part_of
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
funded = [p for p in projects if p.get("funding")]
print(f"{len(funded)} funded projects")
```

## License

See [LICENSE](LICENSE).
