# depfix Action

**Dependabot for APIs.** depfix keeps the SDKs your code uses (OpenAI, Stripe, Sentry and dozens more) up to date. It opens a pull request for each new version and, when a version breaks your code, rewrites the affected lines and checks them with your tests.

No API key or secret needed.

## Set up

**Easiest: one command** with the [GitHub CLI](https://cli.github.com):

```bash
gh extension install bedilk/gh-depfix
gh depfix enable                 # this repository
gh depfix enable --org my-org    # every repository in an organization
```

It opens a pull request that adds the workflow and turns on the one setting depfix needs. Merge it and you're done.

**Or by hand:** add `.github/workflows/depfix.yml`:

```yaml
name: depfix
on:
  schedule:
    - cron: '0 8 * * 1'  # every Monday at 8am UTC
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  depfix:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: bedilk/depfix-action@v1
```

and enable **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**. If you skip that setting, depfix still runs and gives you a one-click link to each pull request on the run page.

`@v1` always points at the latest 1.x release, so the file never needs editing.

## What it does

- One pull request per dependency, for npm, PyPI and RubyGems, in your version style. Majors and code changes open as drafts.
- Updates that PR when a newer release comes out, rebases it when it conflicts, closes it when it's no longer needed.
- Comment `@depfix rebase`, `@depfix recreate`, `@depfix ignore this version`, `@depfix ignore this major version`, `@depfix ignore this dependency` or `@depfix ignore this provider` on a depfix PR.
- Optional settings (`schedule`, `labels`, `reviewers`, `groups`, `ignore`) go in a [`.depfix.yml`](https://github.com/bedilk/depfix-agents/blob/main/.depfix.yml.example).

## Inputs

All optional.

| Input | Default | Purpose |
|---|---|---|
| `provider` | detect | Comma-separated provider ids, e.g. `openai,stripe`. |
| `dry-run` | `false` | `true` plans without opening PRs. |
| `mode` | `ci` | `ci` runs everything; `scan`, `plan` and `apply` run one stage. |
| `llm-service-url` | depfix hosted service | LLM service the run sends model calls to. |
| `github-token` | workflow token | Token used to read the repo and open PRs. |
| `python-version` | `3.11` | Python used to run depfix. |

The tool itself is [`depfix-ai` on PyPI](https://pypi.org/project/depfix-ai/); source and issues are at [bedilk/depfix-agents](https://github.com/bedilk/depfix-agents).
