# depfix Action

**Dependabot for APIs.** On a schedule, depfix detects the provider SDKs your repository uses (OpenAI, Stripe, Sentry and more), finds version drift and affected call sites, and opens a pull request per upgrade.

This repository only holds the GitHub Action. The tool itself is [`depfix-ai` on PyPI](https://pypi.org/project/depfix-ai/); source and issues live at [bedilk/depfix-agents](https://github.com/bedilk/depfix-agents).

## Usage

Add `.github/workflows/depfix.yml`:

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
      - uses: bedilk/depfix-action@v0.3.2
```

One setting to enable once: **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**.

No API key, secret or GitHub App is needed. Claude calls go through depfix's hosted LLM service, which authenticates each run by its workflow token; usage is capped per repository per day.

## What it does

- Opens one pull request per dependency (npm, PyPI, RubyGems), keeping your version-range style. Majors and code changes open as drafts.
- Updates that PR when a newer release comes out, rebases it when it conflicts, and closes it when it is no longer needed.
- Comment `@depfix rebase`, `@depfix recreate`, `@depfix ignore this version`, `@depfix ignore this major version`, `@depfix ignore this dependency` or `@depfix ignore this provider` on a depfix PR. Commands run on the next run; to run them immediately, also trigger the workflow on `issue_comment` (see the [depfix README](https://github.com/bedilk/depfix-agents#keeping-pull-requests-current)).

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `provider` | detect | Comma-separated provider ids, e.g. `openai,stripe`. Empty detects them from your manifests. |
| `dry-run` | `false` | `true` scans and plans without opening PRs. |
| `mode` | `ci` | `ci` runs everything; `scan`, `plan` and `apply` run one stage. |
| `llm-service-url` | depfix hosted service | LLM service the run sends Claude requests to. |
| `github-token` | workflow token | Token used to read the repo and open PRs. |
| `python-version` | `3.11` | Python used to run depfix. |

Per-repository rules (providers to include or skip, paths, draft PRs) go in a `.depfix.yml` at the repository root.
