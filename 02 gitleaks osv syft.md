---
marp: true
theme: deeptrustxai
paginate: true
---

<!-- _class: cover -->

# Part 2 — Secrets, Dependencies & SBOM
## Gitleaks · OSV-Scanner · Syft

**DeepTrustxAI DevSecOps Workshop** · Module 2

---

<!-- _class: divider -->

# Module 2
## Secrets, Dependency Scanning and Software Bill of Materials

---

# Why This Module Matters

Three questions every team should be able to answer — and almost none can:

> **1.** Are there any credentials in our git history that attackers could use?

> **2.** Are we shipping libraries with known CVEs to our users right now?

> **3.** If a critical CVE drops tonight, can we tell in one hour whether we are affected?

## The Tools That Answer Each Question

| Question | Tool |
|----------|------|
| Credentials in git history | **Gitleaks** |
| Known CVEs in dependencies | **OSV-Scanner** |
| Complete component inventory | **Syft** (SBOM) |

> Log4Shell (2021): organisations **with** an SBOM knew within hours.  
> Organisations **without** one spent days doing manual inventory.

---

<!-- _class: divider -->

# Gitleaks
## Secrets Detection Across Git History

---

# Gitleaks — What It Detects

Scans git commit history, staged files, and source trees for **hardcoded secrets**.

- 160+ built-in patterns: AWS, GCP, Azure, GitHub, Stripe, Twilio, SendGrid, JWT, SSH private keys, PEM certificates, database connection strings...
- Key insight: **a secret deleted in a later commit is still in git history** — Gitleaks finds it

## Install

```bash
brew install gitleaks                       # macOS
apt install gitleaks                        # Debian/Ubuntu
docker pull zricethezav/gitleaks
```

## Core Commands

```bash
gitleaks detect --source .                  # scan directory + full git history
gitleaks detect --source . --no-git         # scan files only, ignore git
gitleaks detect --log-opts='HEAD~20..HEAD'  # last 20 commits only
gitleaks protect --staged                   # scan git staged files (pre-commit hook)
gitleaks detect --report-format json --report-path leaks.json
```

## Baseline — Suppress Known Findings

```bash
gitleaks detect --report-format json --report-path baseline.json   # first run
gitleaks detect --baseline-path baseline.json                      # future runs: new leaks only
```

---

# Gitleaks — Live Example

## Vulnerable File

```python
# config.py — intentionally bad
AWS_ACCESS_KEY_ID     = 'AKIAIOSFODNN7EXAMPLE'
AWS_SECRET_ACCESS_KEY = 'wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY'
STRIPE_SECRET_KEY     = 'sk_live_4eC39HqLyjWDarjtT1zdp7dc'
GITHUB_TOKEN          = 'ghp_16C7e42F292c6912E7710c838347Ae178B4a'
DATABASE_URL          = 'postgresql://admin:SuperSecret@db:5432/prod'
```

## Gitleaks Output

```
Finding: AWS Access Key
  File:   config.py  Line: 2
  RuleID: aws-access-token
  Secret: AKIAIOSFODNN7EXAMPLE
  Commit: a3f1c9d  Author: dev@example.com

Finding: Stripe API Key
  File:   config.py  Line: 4
  RuleID: stripe-api-key
  Secret: sk_live_4eC39HqL...
```

## What To Do Immediately

1. **Rotate** the credential in the provider console — deletion from the repo is not enough
2. **Purge** from history with `git filter-repo --path config.py --invert-paths`
3. **Replace** with environment variables or a secrets manager (AWS Secrets Manager, HashiCorp Vault)
4. **Add** the pre-commit hook so it never happens again

---

# Gitleaks — Custom Rules

```toml
# .gitleaks.toml
[extend]
  useDefault = true              # keep all 160+ built-in rules

[[rules]]
  id          = 'internal-service-token'
  description = 'Internal microservice auth token'
  regex       = '''SVC-[A-Z]{4}-[0-9a-f]{32}'''
  keywords    = ['SVC-']
  severity    = 'critical'

[[rules]]
  id          = 'internal-db-password'
  description = 'Hardcoded DB password in config files'
  regex       = '''db_password\s*=\s*["'][^"']{8,}["']'''
  path        = '''(?i)(config|settings|env)\.py'''
  severity    = 'critical'
```

```bash
gitleaks detect --config .gitleaks.toml --source .
```

## Pre-Commit Hook Setup

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

```bash
pre-commit install   # installs hook — now runs on every git commit
```

---

<!-- _class: divider -->

# OSV-Scanner
## Software Composition Analysis

---

# OSV-Scanner — What It Does

Maps your project's dependency files to the **OSV (Open Source Vulnerabilities)** database — a unified feed aggregating NVD, GitHub Security Advisories, OSS-Fuzz, PyPA, and Go Vulnerability DB.

## Supported Lockfile Formats

`requirements.txt` · `Pipfile.lock` · `package-lock.json` · `yarn.lock` · `pom.xml` · `build.gradle` · `go.sum` · `Cargo.lock` · `composer.lock` · `Gemfile.lock`

## Install and Run

```bash
go install github.com/google/osv-scanner/cmd/osv-scanner@latest
brew install osv-scanner

osv-scanner --lockfile requirements.txt
osv-scanner --lockfile package-lock.json --format json
osv-scanner --recursive .                   # find all lockfiles in the repo
osv-scanner --sbom sbom.json               # scan from a pre-generated SBOM
```

## Severity Guide

| CVSS Score | Severity | Action |
|------------|----------|--------|
| 9.0 – 10.0 | **Critical** | Fix immediately, consider blocking deploy |
| 7.0 – 8.9 | **High** | Fix within 7 days |
| 4.0 – 6.9 | Medium | Fix within 30 days |
| 0.0 – 3.9 | Low | Monitor, fix at next sprint |

---

# OSV-Scanner — Vulnerable App Example

## requirements.txt With Known CVEs

```text
Django==3.2.0         # CVE-2022-36359  CVSS 8.8  — open redirect
Pillow==8.3.1         # CVE-2022-22816  CVSS 9.1  — heap buffer overflow
requests==2.25.1      # CVE-2023-32681  CVSS 6.1  — header leak on redirect
cryptography==3.3.2   # CVE-2023-49083  CVSS 7.5  — NULL pointer deref
PyYAML==5.3.1         # CVE-2020-14343  CVSS 9.8  — arbitrary code execution
```

## OSV-Scanner Output

```
Package       Version   Vulnerability    Severity   Fixed In
-----------   -------   --------------   --------   ---------
Django        3.2.0     CVE-2022-36359   HIGH       >= 4.2.1
Pillow        8.3.1     CVE-2022-22816   CRITICAL   >= 9.3.0
requests      2.25.1    CVE-2023-32681   MEDIUM     >= 2.31.0
cryptography  3.3.2     CVE-2023-49083   HIGH       >= 42.0.0
PyYAML        5.3.1     CVE-2020-14343   CRITICAL   >= 6.0.1
```

## Fixed requirements.txt

```text
Django>=4.2.1
Pillow>=9.3.0
requests>=2.31.0
cryptography>=42.0.0
PyYAML>=6.0.1
```

---

<!-- _class: divider -->

# Syft
## Software Bill of Materials (SBOM)

---

# What Is an SBOM?

A **Software Bill of Materials** is a complete, machine-readable inventory of every component in your software — like the ingredient label on food packaging, but for your application.

- Lists: package names, versions, licenses, checksums, and dependency relationships
- **Required** by US Executive Order 14028 for federal software suppliers
- Enables: rapid CVE response, license auditing, supply chain visibility

## Identifying an SBOM Manually (Before Tools)

```bash
# Quick and dirty — top-level Python packages only
pip list --format=freeze > manual_sbom.txt
cat manual_sbom.txt
# Django==4.2.1
# requests==2.31.0
```

**Problem:** `pip list` only shows top-level packages. It misses:
- Transitive dependencies (the deps of your deps)
- Checksums and hashes per package
- License information
- Container OS-level packages

**That is what Syft solves.**

## Two Standard Formats

| Format | Standard Body | Best For |
|--------|--------------|---------|
| **SPDX** | Linux Foundation | Legal compliance, government requirements |
| **CycloneDX** | OWASP | Security analysis, VEX, vulnerability context |

---

# Syft — Generating SBOMs

```bash
# Install
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh
brew install syft

# Generate SBOMs
syft .                                      # scan directory, table output
syft . -o spdx-json     > sbom.spdx.json   # SPDX JSON
syft . -o cyclonedx-json > sbom.cdx.json   # CycloneDX JSON
syft python:3.11-slim                       # scan a container image
syft python:3.11-slim -o spdx-json > container-sbom.json
```

## What Syft Captures That pip list Misses

| | `pip list` | Syft |
|--|-----------|------|
| Top-level packages | ✅ | ✅ |
| Transitive dependencies | ❌ | ✅ |
| SHA256 checksums per package | ❌ | ✅ |
| License per package | ❌ | ✅ |
| Package URL (PURL) | ❌ | ✅ |
| OS packages in container | ❌ | ✅ |

---

# SBOM — SPDX and CycloneDX Examples

## SPDX JSON — One Package Entry

```json
{
  "SPDXID": "SPDXRef-requests",
  "name": "requests",
  "versionInfo": "2.25.1",
  "licenseConcluded": "Apache-2.0",
  "downloadLocation": "https://pypi.org/project/requests/2.25.1",
  "checksums": [{ "algorithm": "SHA256", "checksumValue": "9f103b..." }],
  "externalRefs": [{ "referenceType": "purl",
                     "referenceLocator": "pkg:pypi/requests@2.25.1" }]
}
```

## CycloneDX — A Vulnerable Component (Log4Shell)

```json
{
  "name": "log4j-core",
  "version": "2.14.1",
  "purl": "pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1",
  "licenses": [{ "license": { "id": "Apache-2.0" } }],
  "vulnerabilities": [{
    "id": "CVE-2021-44228",
    "ratings": [{ "severity": "critical", "score": 10.0 }]
  }]
}
```

> **Log4Shell — CVSS 10.0.** Teams with a CycloneDX SBOM knew within **minutes** whether `log4j-core@2.14.1` was in their software. Teams without one spent days doing manual inventory.

---

# SBOM — License Compliance

Every SBOM entry includes the **SPDX license identifier**. This matters: including a GPL-licensed library in proprietary software may trigger a copyleft obligation.

## Risky Licenses

| License | Risk Level | Notes |
|---------|-----------|-------|
| GPL-2.0, GPL-3.0 | 🔴 High | Strong copyleft — may require open-sourcing your code |
| AGPL-3.0 | 🔴 High | Even stronger — network use triggers copyleft |
| LGPL-2.1 | 🟡 Medium | Usually safe if linking dynamically |
| MIT, Apache-2.0, BSD | 🟢 Low | Permissive — business-friendly |

## Query Your SBOM for Risky Licenses

```bash
# List all unique licenses in the SBOM
cat sbom.spdx.json | jq -r '.packages[].licenseConcluded' | sort | uniq -c | sort -rn

# Find all GPL-licensed packages
cat sbom.spdx.json | jq -r \
  '.packages[] | select(.licenseConcluded | test("GPL")) | .name + " " + .versionInfo'
```

---

# Module 2 Summary

## What Each Tool Answers

| Tool | The Question | The Action |
|------|-------------|------------|
| **Gitleaks** | Are there credentials in our git history? | Rotate → purge history → add pre-commit hook |
| **OSV-Scanner** | Are our dependencies vulnerable? | Upgrade to patched versions → add to CI |
| **Syft** | What is inside our software? | Generate SBOM at every release → feed to OSV-Scanner |

## Quick Wins — Do These This Week

1. Run `gitleaks detect --source .` on your most important repo right now
2. Run `osv-scanner --recursive .` and look at what Critical CVEs are already there
3. Run `syft . -o cyclonedx-json > sbom.json` and check for GPL licenses

## Together They Cover

- **OWASP A02** Cryptographic failures → Gitleaks (hardcoded keys)
- **OWASP A06** Vulnerable components → OSV-Scanner + Syft
- **OWASP A08** Software and data integrity failures → Syft (checksums, license audit)

---

<!-- _class: divider -->

# Up Next
## Part 3 — Trivy, OWASP Noir and the Platform
### Container Security · Attack Surface · Unified Pipeline