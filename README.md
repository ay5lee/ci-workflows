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

## Suppressing False Positives

- **Trivy:** Add a `.trivyignore` file at the root of the calling repository.
- **Semgrep:** Add a `.semgrepignore` file at the root of the calling repository.
