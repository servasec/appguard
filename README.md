<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="frontend/public/assets/appguard-mark.svg">
    <img src="frontend/public/assets/appguard-mark.svg" alt="appguard open source ASPM" width="100" height="100">
  </picture>
</p>

<h1 align="center">appguard - Open Source ASPM</h1>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="https://www.shieldcn.dev/github/stars/servasec/appguard.svg?variant=secondary&amp;size=sm&amp;mode=dark"><img alt="GitHub Stars" src="https://www.shieldcn.dev/github/stars/servasec/appguard.svg?variant=secondary&amp;size=sm&amp;mode=light"></picture>
<a style="text-decoration:none" href="https://github.com/servasec/appguard/releases" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://www.shieldcn.dev/github/release/servasec/appguard.svg?size=sm&amp;mode=dark"><img alt="Release" src="https://www.shieldcn.dev/github/release/servasec/appguard.svg?size=sm&amp;mode=light"></picture></a>
<a href="https://discord.com/invite/wJZ2v5YNtD" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/discord/members/wJZ2v5YNtD.svg?variant=secondary&amp;mode=dark"><img alt="badge" src="https://shieldcn.dev/discord/members/wJZ2v5YNtD.svg?variant=secondary&amp;mode=light"></picture></a>
<a href="https://docs.servasec.com" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/docs.servasec.com.svg?variant=ghost&color=6f4599"><img alt="badge" src="https://shieldcn.dev/badge/docs.servasec.com.svg?variant=ghost&color=6f4599"></picture></a>
<a href="./LICENSE" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset="https://www.shieldcn.dev/github/license/servasec/appguard.svg?size=sm&amp;mode=dark"><img alt="License" src="https://www.shieldcn.dev/github/license/servasec/appguard.svg?size=sm&amp;mode=light"></picture></a>
</p>

**Open core ASPM for teams that already run security scanners.** appguard imports reports from 49 scanner types plus generic SARIF, keeps the findings in one self-hosted dashboard, and tracks each finding from triage to a verified fix across releases.

- **Use the scanners you already have.** Run them in CI, then upload their report. appguard parses, deduplicates, and tracks the findings; it does not run scanners.
- **Work the full finding lifecycle.** Filter, assign, comment, set due dates, update status, sync GitHub or GitLab issues, and send webhook notifications.
- **Prove remediation.** Compare two application versions to see which findings are fixed, new, or still present.

<p align="center">
  <a href="https://docs.servasec.com/docs/appguard">Documentation</a> ·
  <a href="https://docs.servasec.com/docs/appguard/product-tour">Product tour</a> ·
  <a href="https://servasec.com/pricing">Pricing</a> ·
  <a href="https://servasec.com/appguard/scanners">Scanner catalog</a>
</p>

## Product tour and first scan

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/02-dashboard-dark.png">
    <img src="screenshots/02-dashboard.png" alt="appguard dashboard showing total findings, severity and status breakdowns, top findings, and risk distribution" width="100%">
  </picture>
</p>
<p align="center"><em>Dashboard with finding totals, severity and status breakdowns, scan activity, and risk overview (demo data).</em></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/03-findings-dark.png">
    <img src="screenshots/03-findings.png" alt="appguard findings list with filters for application, version, scan, severity, status and scanner, plus assignment and due date columns" width="100%">
  </picture>
</p>
<p align="center"><em>Findings list filtered by application, version, severity, status, and scanner (demo data).</em></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/04-version-compare-dark.png">
    <img src="screenshots/04-version-compare.png" alt="appguard version comparison showing fixed, new and still present findings between two application versions" width="100%">
  </picture>
</p>
<p align="center"><em>Version comparison showing findings that are fixed, new, or still present between two versions (demo data).</em></p>

- [Browse the appguard product tour](https://docs.servasec.com/docs/appguard/product-tour)
- [Run your first scan (English)](https://docs.servasec.com/docs/appguard/getting-started/first-scan)
- [Réaliser son premier scan (français)](https://docs.servasec.com/docs/appguard/getting-started/first-scan-fr)

## Features

| Feature | Free | Pro |
|---------|:----:|:---:|
| Findings management and lifecycle | ✓ | ✓ |
| Dashboard with enriched stats | ✓ | ✓ |
| Applications, versions, and groups | ✓ | ✓ |
| Team-based collaboration | ✓ | ✓ |
| Webhook notifications | ✓ | ✓ |
| RBAC and resource-level permissions | ✓ | ✓ |
| Issue Tracker (GitHub, GitLab) | ✓ | ✓ |
| Native repository connections (GitHub App, GitLab OAuth) | ✓ | ✓ |
| CI ingestion guides (GitHub Actions, GitLab CI, shell) | ✓ | ✓ |
| Scanner report ingestion (49 scanners + SARIF) | ✓ | ✓ |
| Version comparison | ✓ | ✓ |
| Risk scoring (severity, EPSS, age, asset criticality) | | ✓ |
| SSO (GitHub, GitLab, OIDC) | | ✓ |
| Audit log | | ✓ |
| MCP server (SSE, Streamable HTTP) | | ✓ |
| Support | Community | Email |

Free includes unlimited applications and team members. SAML, SLA management, and advanced reporting are not part of the current Pro offer.

## Scanner support

appguard ships **50 report parsers**: 49 scanner-specific parsers plus generic **SARIF 2.1.0**. You keep running scanners in GitHub Actions, GitLab CI, or another pipeline and upload their reports; the generated integration step only performs the upload. Inputs are JSON, JSONL, or SARIF depending on the scanner.

<details>
<summary>Supported scanners</summary>

- **SAST and secrets:** Semgrep, Gitleaks, TruffleHog, Gosec, Bandit, Detect Secrets, Flawfinder, Horusec, Njsscan, PMD, Cppcheck, Secretlint, Nosey Parker
- **SCA and dependencies:** Trivy, Grype, Snyk, OSV-Scanner, npm audit, pip-audit, Govulncheck, yarn audit, pnpm audit, cargo audit, Composer audit
- **IaC, Kubernetes, and cloud:** Checkov, tfsec, Terrascan, KICS, cfn-nag, Kubescape, kube-bench, kube-linter, Kubeaudit, Popeye, Docker Bench Security, Dockle, Trivy Operator, Scout Suite, Prowler
- **DAST and network:** Nuclei, Nmap, Nikto, Naabu, httpx, WPScan, SSLyze, testssl.sh, ffuf, dirsearch
- **Generic:** SARIF 2.1.0

</details>

The scanner types in a running instance list the accepted format for each scanner, and administrators can disable individual types. See the [scanner integration guide](https://docs.servasec.com/docs/appguard/integrations/scanners) for the upload flow and the [scanner catalog](https://servasec.com/appguard/scanners) for overviews.

## Quick start

**Prerequisites:** Docker Engine and Docker Compose v2 on Linux. For production, point a domain at the host and serve the instance over HTTPS. Manual Compose commands also need `make`; `make test` needs Go and Node.js/npm with frontend dependencies installed from `frontend/package-lock.json` (`npm ci`).

### Install with the script (recommended)

The installer downloads the deployment files and pulls the published images from `registry.gitlab.com`.

```bash
curl -fsSL https://servasec.com/install.sh | sh
```

**Interactive mode** (prompts for admin password, domain, registration, and optional SSO):

```bash
curl -fsSL https://servasec.com/install.sh | sh -s -- -i
```

**Build from source** (local build instead of pulling published images):

```bash
curl -fsSL https://servasec.com/install.sh | sh -s -- --local-build
```

The installer prints the admin password; save it and change it after the first sign-in.

**Install with pro features**:

```bash
# Pull mode: uses the private backend-pro image from the appguard-pro project (authenticate first)
docker login registry.gitlab.com -u $CUSTOMER_UUID -p $CUSTOMER_TOKEN
curl -fsSL https://servasec.com/install.sh | sh -s -- --pro
```

Pro features are available with a valid appguard subscription.
Please refer to [servasec.com/pricing](https://servasec.com/pricing) to obtain one.

### Manual setup (Docker Compose)

```bash
git clone https://github.com/servasec/appguard.git
cd appguard
cp .env.example .env
# Set APPGUARD_PUBLIC_DOMAIN and APPGUARD_PUBLIC_URL to your real HTTPS domain.
# Generate a unique value for POSTGRES_PASSWORD and each *_SECRET / encryption key:
openssl rand -base64 32
# Set APPGUARD_ADMIN_PASSWORD to a unique password. Registration stays disabled by default.
# Keep APPGUARD_IMAGE_TAG pinned to the release you intend to deploy.

# Pull the published images from registry.gitlab.com
make community

# Or build from source instead
make community-build
```

The example environment is intentionally non-deployable until its `REPLACE_WITH_...` values
are replaced. Do not expose the instance while any example value remains.

See [backup and restore guidance](docs/operations/backup-and-restore.md) before upgrading a
production instance.

appguard teams and groups are access scopes inside one deployment, not customer tenant boundaries.
For isolation requirements, see the [deployment boundary guidance](docs/architecture/deployment-boundaries.md).

## MCP server (Pro)

Pro includes an [MCP (Model Context Protocol) server](https://docs.servasec.com/docs/appguard/2.4/advanced/mcp-server) for AI agents. It exposes tools for applications, findings, scans, versions, and dashboard data.

| Transport | Endpoint |
|-----------|----------|
| SSE | `GET /mcp` |
| Streamable HTTP | `POST /mcp` |

Connect an MCP-compatible client to `https://<your-domain>/mcp` with an API key or JWT token. Requires a Pro license key.

## Architecture

The production stack runs four containers with Docker Compose:

- **caddy**: HTTPS reverse proxy and TLS termination
- **frontend**: Next.js web interface
- **backend**: Go API for authentication, RBAC, report ingestion and parsing, webhooks, and integrations
- **db**: PostgreSQL 17

Images are pulled from `registry.gitlab.com/servasec/appguard`, and the tag, domains, and secrets are set in `.env` (see [`.env.example`](.env.example)). A Helm chart for Kubernetes is available in [`deploy/helm/appguard`](deploy/helm/appguard). One deployment is one customer boundary; see the [deployment boundary guidance](docs/architecture/deployment-boundaries.md).

## Frequently Asked Questions

### Is appguard free and open source?

Yes, appguard is licensed under AGPLv3. Self-host it for free, forever. A separate commercial license is required only for Pro features (audit log, MCP Server, SSO, etc).

### Which scanners does appguard support?

appguard ingests Semgrep, Trivy, Gitleaks, OSV-Scanner, tfsec, SARIF exports and more. See [supported scanners](https://servasec.com/appguard/scanners) for details.

### Does appguard run the scanners?

No. Run scanners in your CI pipeline and upload their reports. appguard parses, deduplicates, and tracks the findings. The generated CI step uploads an existing report; it does not install or run the scanner.

### When do I need a commercial license?

Pro features (risk scoring, SSO, audit log, and MCP server) require a commercial license. The free core stays under AGPLv3. A commercial license lets you use Pro features in proprietary or internal applications without releasing your source code. See [`COMMERCIAL_LICENSE.md`](./COMMERCIAL_LICENSE.md) and [pricing](https://servasec.com/pricing).

### Is SAML or SLA management available?

Not currently. Pro includes SSO via GitHub, GitLab, or OIDC, risk scoring, the audit log, email support, and the MCP server. SAML, SLA management, and advanced reporting are not included in the current offer.

### Can appguard help with the Cyber Resilience Act (CRA)?

appguard can help centralize vulnerability findings and track remediation work. It does not by itself establish CRA compliance or replace the regulation's reporting obligations.

## Configuration and API

See [configuration](https://docs.servasec.com/docs/appguard/getting-started/configuration) for environment variables and [API reference](https://docs.servasec.com/docs/appguard/api) for API usage. [`.env.example`](.env.example) documents the variables in this repository.

## License

**appguard** is dual-licensed:

- **AGPLv3** - Free, open-source. All standard features included.
- **Commercial License** - Required for shipped Pro features (risk scoring, SSO, audit log and MCP Server).

SAML, SLA management and advanced reporting are not part of the current Pro offer.

See [`LICENSE`](./LICENSE) and [`COMMERCIAL_LICENSE.md`](./COMMERCIAL_LICENSE.md).

## Development

```bash
# Start dev stack with hot-reload
make dev

# View logs
make logs

# Stop
make down

# Run backend tests and verify the frontend
make test

# Start with appguard Pro features (requires ../appguard-pro)
make dev-pro
```

Requires: Docker, Docker Compose, `make`; `make test` also requires Go and Node.js/npm
with frontend dependencies installed from `frontend/package-lock.json` (`npm ci`).
