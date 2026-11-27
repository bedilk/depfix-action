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
      - uses: bedilk/depfix-action@v0.3.0
        with:
          api-key: ${{ secrets.GOOGLE_API_KEY }}
```

Two things to set up once:

1. Add a `GOOGLE_API_KEY` repository secret (a Google AI Studio key for Gemini).
2. Enable **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**.

No GitHub App is needed: the Action uses the workflow's own token.

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `api-key` | — | LLM API key (`GOOGLE_API_KEY`). |
| `provider` | detect | Comma-separated provider ids, e.g. `openai,stripe`. Empty detects them from your manifests. |
| `dry-run` | `false` | `true` scans and plans without opening PRs. |
| `mode` | `ci` | `ci` runs everything; `scan`, `plan` and `apply` run one stage. |
| `llm-provider` | `gemini` | `gemini`, `bedrock` or `ollama`. |
| `github-token` | workflow token | Token used to read the repo and open PRs. |
| `python-version` | `3.11` | Python used to run depfix. |

Per-repository rules (providers to include or skip, paths, draft PRs) go in a `.depfix.yml` at the repository root.
