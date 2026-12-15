# ci-workflows

Centralized reusable GitHub Actions workflows for security scanning across personal repositories.

## Workflows

### 1. Repository Security Scan (`repo-security.yml`)

Runs **Semgrep** (`p/default` SAST) and **Trivy** (`fs` for vulnerabilities, leaked secrets, and Dockerfile/IaC misconfigurations), writes a readable summary to `$GITHUB_STEP_SUMMARY`, and uploads full reports as workflow artifacts.

#### Usage

Add `.github/workflows/security.yml` to any repository:

```yaml
name: Security

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  scan:
    uses: ay5lee/ci-workflows/.github/workflows/repo-security.yml@v1
    with:
      severity: CRITICAL,HIGH
      fail-on-findings: false
```

#### Inputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `severity` | `CRITICAL,HIGH` | Trivy severity levels to report |
| `fail-on-findings` | `false` | Set to `true` to block merges on findings |
| `ignore-unfixed` | `true` | Ignore unfixed OS/library CVEs in Trivy |
| `run-semgrep` | `true` | Enable/disable Semgrep SAST |
| `semgrep-config` | `p/default` | Semgrep ruleset |
| `trivy-scanners` | `vuln,secret,misconfig` | Trivy filesystem scanners |

---

### 2. Pre-Push Docker Image Scan (`image-scan.yml`)

Builds a Docker image locally (without pushing) and scans it with Trivy (`vuln,secret`).

#### Usage

```yaml
jobs:
  image-scan:
    uses: ay5lee/ci-workflows/.github/workflows/image-scan.yml@v1
    with:
      dockerfile: Dockerfile
      context: .
      severity: CRITICAL,HIGH
      fail-on-findings: false
```

---

### 3. Deploy Webhook (`deploy-webhook.yml`)

Triggers either **Portainer** or **Dockhand** (never both) after a Docker image build/push completes.

#### Usage

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      deploy_target:
        description: "Deploy target override"
        type: choice
        default: default
        options: [default, portainer, dockhand, none]

jobs:
  deploy:
    needs: build-and-push
    if: github.event_name == 'workflow_dispatch' || github.ref == 'refs/heads/main'
    uses: ay5lee/ci-workflows/.github/workflows/deploy-webhook.yml@v1
    with:
      target: ${{ (inputs.deploy_target != '' && inputs.deploy_target != 'default' && inputs.deploy_target) || vars.DEPLOY_TARGET || 'portainer' }}
    secrets:
      PORTAINER_WEBHOOK_URL: ${{ secrets.PORTAINER_WEBHOOK_URL }}
      DOCKHAND_WEBHOOK_URL: ${{ secrets.DOCKHAND_WEBHOOK_URL }}
      DOCKHAND_WEBHOOK_SECRET: ${{ secrets.DOCKHAND_WEBHOOK_SECRET }}
```

- Set Repository Variable `DEPLOY_TARGET` to `portainer` (default), `dockhand`, or `none`.
- **Portainer:** requires secret `PORTAINER_WEBHOOK_URL`.
- **Dockhand:** requires secret `DOCKHAND_WEBHOOK_URL` and optional `DOCKHAND_WEBHOOK_SECRET` (computes `X-Hub-Signature-256` HMAC-SHA256 when set).

## Suppressing False Positives

- **Trivy:** Add a `.trivyignore` file at the root of the calling repository.
- **Semgrep:** Add a `.semgrepignore` file at the root of the calling repository.
