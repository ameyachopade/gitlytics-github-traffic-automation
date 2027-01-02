<div align="center">

<img src="https://raw.githubusercontent.com/ameyachopade/gitlytics/main/assets/logo.png" alt="Gitlytics Logo" width="140" />

# Gitlytics Traffic Sync Automation

### Automated Long-Term Repository Traffic Vault & Historical Telemetry

Zero-maintenance GitHub Action running on the 1st, 8th, 15th, and 22nd of each month to capture, deduplicate, and archive views, clones, referrers, paths, stars, forks, and releases into monthly CSV vaults.

[![GitHub Actions](https://api.gitlytics.dev/api/badge/tech.svg?slug=githubactions&style=icon_label_value&label=Sync&value=Automated&theme=gitlytics-dark&variant=clay)](https://github.com/features/actions)
[![Python](https://api.gitlytics.dev/api/badge/tech.svg?slug=python&style=icon_label_value&label=Python&value=3.11%2B&theme=gitlytics-dark&variant=clay)](https://www.python.org/)

<br/>

<!-- GITLYTICS:ECOSYSTEM_BADGES:START -->
[![PyPI](https://api.gitlytics.dev/api/badge/pypi/gitlytics.svg?label=PyPI&color=E25A1C&theme=gitlytics-dark&variant=clay)](https://pypi.org/project/gitlytics/)
[![npm](https://api.gitlytics.dev/api/badge/npm/@gitlytics/cli.svg?label=npm&color=E25A1C&theme=gitlytics-dark&variant=clay)](https://www.npmjs.com/package/@gitlytics/cli)
[![License](https://api.gitlytics.dev/api/badge/static.svg?label=License&message=Apache+2.0&color=334155&theme=gitlytics-dark&variant=clay)](LICENSE)
[![Agent Skills](https://api.gitlytics.dev/api/badge/skills/ameyachopade/gitlytics-plugin.svg?label=skills.sh&color=334155&theme=gitlytics-dark&variant=clay)](https://skills.sh/ameyachopade/gitlytics-plugin)
[![MCP](https://api.gitlytics.dev/api/badge/static.svg?label=MCP&message=OAuth+2.1&color=E25A1C&theme=gitlytics-dark&variant=clay)](https://docs.gitlytics.dev/mcp)

<br/>

[![Home](https://api.gitlytics.dev/api/badge/static.svg?label=Site&message=gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://gitlytics.dev)
[![Dashboard](https://api.gitlytics.dev/api/badge/static.svg?label=App&message=dashboard.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://dashboard.gitlytics.dev)
[![Portfolio](https://api.gitlytics.dev/api/badge/static.svg?label=Portfolio&message=portfolio.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://portfolio.gitlytics.dev)
[![Widgets](https://api.gitlytics.dev/api/badge/static.svg?label=Widgets&message=widgets.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://widgets.gitlytics.dev)
[![Docs](https://api.gitlytics.dev/api/badge/static.svg?label=Docs&message=docs.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://docs.gitlytics.dev)
[![Blog](https://api.gitlytics.dev/api/badge/static.svg?label=Blog&message=blog.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://blog.gitlytics.dev)
<!-- GITLYTICS:ECOSYSTEM_BADGES:END -->

<br/>

**[How It Works](#-the-smart-7-day-overlap-strategy)** · **[Setup](#-setup-guide)** · **[Inputs](#-action-inputs-reference)** · **[Visualize](#-visualizing-your-data)** · **[Ecosystem](#-the-gitlytics-ecosystem)**

</div>

---

<div align="center">
  <img src="./assets/traffic_automation_thumbnail_1.png" alt="Gitlytics Traffic Automation Showcase" width="100%" />
</div>

---

## ⏱️ The Smart 7-Day Overlap Strategy

GitHub's native traffic insights only expose a short rolling window. Running an action every day wastes runner minutes; running monthly risks gaps.

Gitlytics runs on the **1st, 8th, 15th, and 22nd of each month** (`cron: '0 17 1,8,15,22 * *'`):

- **0 Missed Data** - 7-day overlap absorbs failed or delayed runs without losing metrics.
- **80%+ CI Minutes Saved** - 4 runs/month instead of 30.
- **Automatic Deduplication** - The Action installs the pinned `gitlytics==0.16.0` from `.gitlytics-version` and merges date ranges cleanly into `data/traffic_YYYY-MM.csv`. It uses the PyPI wheel when that version is published, otherwise the matching public source commit.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'darkMode': true, 'background': 'transparent', 'primaryColor': '#221f1c', 'primaryTextColor': '#f5f1ec', 'primaryBorderColor': '#4a4139', 'lineColor': '#a89f96', 'secondaryColor': '#191614', 'tertiaryColor': '#191614', 'clusterBkg': '#191614', 'clusterBorder': '#3b342d', 'titleColor': '#f5f1ec', 'edgeLabelBackground': '#191614', 'fontSize': '14px' }}}%%
flowchart LR
    A["GitHub Traffic API<br/>(Rolling Window)"] -- "1st, 8th, 15th & 22nd<br/>(7-Day Safety Margin)" --> B["Gitlytics Action Engine<br/>(gitlytics sync)"]
    B -- "Deduplicate & Partition" --> C[("Monthly CSV Vaults<br/>data/traffic_YYYY-MM.csv")]
    C --> D["Gitlytics Cloud Workspace<br/>dashboard.gitlytics.dev"]
    C --> E["Dynamic SVG Profile<br/>Widgets & Cards"]

    classDef nodeDark fill:#221f1c,stroke:#4a4139,color:#f5f1ec,stroke-width:1.2px
    classDef vaultStyle fill:#261f1a,stroke:#D94A1E,color:#f5f1ec,stroke-width:1.6px
    class A,B,D,E nodeDark
    class C vaultStyle
```

---

## ⚡ Setup Guide

### Option A: Reusable GitHub Action (Recommended)

1. **Create a Fine-Grained PAT** - GitHub **Settings → Developer settings → Personal access tokens → Fine-grained tokens**. Select your target repo(s) and set **Administration: Read** + **Metadata: Read**. *(Read is sufficient; write would grant unnecessary admin rights.)*
2. **Add Secret** - In your repo, go to **Settings → Secrets and variables → Actions** and add `TRAFFIC_TOKEN`.
3. **Add `.github/workflows/traffic.yml`**:

```yaml
name: Gitlytics Traffic Sync

on:
  schedule:
    - cron: '0 17 1,8,15,22 * *'  # 1st, 8th, 15th & 22nd at 17:00 UTC
  workflow_dispatch:

jobs:
  sync-traffic:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: write
    steps:
      - name: Checkout Repository
        uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2

      - name: Sync Traffic Data
        id: gitlytics
        uses: ameyachopade/gitlytics-github-traffic-automation@v1.2.0
        with:
          traffic_token: ${{ secrets.TRAFFIC_TOKEN }}
          data_dir: 'data/'
          # repository: 'owner/repo' # or 'owner/r1, owner/r2' or 'all'
          # branch: 'traffic-vault'
          # metrics: 'views clones referrers paths stars forks releases'

      - name: Report archive result
        env:
          ROWS_CHANGED: ${{ steps.gitlytics.outputs.changed }}
        run: echo "New rows committed: ${ROWS_CHANGED:-false}"
```

> [!IMPORTANT]
> `actions/checkout` must run before this action. Pin a release tag (`@v1.2.0`) or commit SHA rather than a moving branch.

### Option B: Dedicated Private Traffic Vault (Template Repo)

1. Click **Use this template → Create a new repository** and set visibility to **Private**.
2. Add `TRAFFIC_TOKEN` under **Settings → Secrets and variables → Actions**.
3. Run **Actions → Fetch GitHub Traffic → Run workflow** (`repository: 'all'` archives all accessible **public** repos; private repositories are opt-in via `include_private: 'true'`).

---

## ⚙️ Action Inputs Reference

| Input | Description | Required | Default |
| :--- | :--- | :---: | :--- |
| `traffic_token` | GitHub PAT (fine-grained **Administration: Read** + **Metadata: Read**, or classic `repo`) | **Yes** | - |
| `repository` | `owner/repo`, comma-separated list, or `all` | No | current repo *(template: `'all'`)* |
| `data_dir` | Relative directory where monthly CSV files are saved | No | `'data/'` |
| `metrics` | Space-separated metrics to capture | No | `'views clones referrers paths stars forks releases'` |
| `branch` | Target branch for commits | No | current branch |
| `include_private` | Include private repos when `repository: 'all'` | No | `'false'` |

| Output | Description |
| :--- | :--- |
| `changed` | `true` when new traffic rows were committed and pushed, `false` otherwise |
| `data_dir` | Directory containing the archived traffic CSV files |

---

## 📊 Visualizing Your Data

- **Web Studio** - Upload monthly CSVs directly to **[dashboard.gitlytics.dev](https://dashboard.gitlytics.dev)**.
- **CI Step Summary** - Pipe `gitlytics report --data-dir ./data --format md >> "$GITHUB_STEP_SUMMARY"`.
- **Profile Cards** - Embed dynamic SVGs from **[widgets.gitlytics.dev](https://widgets.gitlytics.dev)**.
- **Pandas / DuckDB**:

```python
import pandas as pd
df = pd.read_csv("data/traffic_2026-06.csv")
print(df.groupby("repository")[["views", "unique_visitors"]].sum())
```

---

## 🔗 The Gitlytics Ecosystem

| Project | Role | Link |
| :--- | :--- | :--- |
| **[gitlytics](https://github.com/ameyachopade/gitlytics)** | Core Python library, CLI, `gitlytics-gate` Action & local dashboard | [PyPI](https://pypi.org/project/gitlytics/) |
| **[gitlytics-npm](https://github.com/ameyachopade/gitlytics-npm)** | Zero-dependency Node.js CLI, JS/TS SDK & dual-mode MCP | [npm (`@gitlytics/cli`)](https://www.npmjs.com/package/@gitlytics/cli) |
| **[gitlytics-plugin](https://github.com/ameyachopade/gitlytics-plugin)** | Official multi-host plugin, MCP configs, 7 Agent Skills & 3 delegate agents | [skills.sh](https://skills.sh/ameyachopade/gitlytics-plugin) |
| **[gitlytics-github-traffic-automation](https://github.com/ameyachopade/gitlytics-github-traffic-automation)** *(this repo)* | Composite GitHub Action for automated CSV traffic backups | [GitHub Action](https://github.com/ameyachopade/gitlytics-github-traffic-automation) |
| **Web & Cloud Apps** | Dashboard, Portfolio, Widgets, Docs, Blog, Changelog & API | [dashboard](https://dashboard.gitlytics.dev) · [portfolio](https://portfolio.gitlytics.dev) · [widgets](https://widgets.gitlytics.dev) · [docs](https://docs.gitlytics.dev) · [blog](https://blog.gitlytics.dev) · [changelog](https://gitlytics.dev/changelog) · [api](https://api.gitlytics.dev) |

---

## 🤝 Contributing, Security & License

- **Contributing** - [`CONTRIBUTING.md`](CONTRIBUTING.md)
- **Security** - [`SECURITY.md`](SECURITY.md) (least-privilege PAT scopes & script-injection defenses)
- **License** - **Apache License 2.0**. See [`LICENSE`](LICENSE) for details.

<div align="center">

<sub>If this automation saved your GitHub traffic history, consider leaving a <b>⭐ Star on <a href="https://github.com/ameyachopade/gitlytics-github-traffic-automation">GitHub</a></b>.</sub>

</div>
