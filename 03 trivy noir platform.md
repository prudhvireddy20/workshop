---
marp: true
theme: deeptrustxai
paginate: true
---

<!-- _class: cover -->

# Part 3 — Container, Attack Surface & Platform
## Trivy · OWASP Noir · Bringing It Together

**DeepTrustxAI DevSecOps Workshop** · Module 3

---

<!-- _class: divider -->

# Trivy
## Multi-Target Security Scanner

---

# Trivy — Five Scan Types in One Tool

| Scan Type | What It Covers |
|-----------|---------------|
| **Container images** | OS packages + language packages inside every image layer |
| **Filesystems** | Language packages from lockfiles in a local directory |
| **Git repos** | Remote scan without cloning: `trivy repo https://github.com/org/repo` |
| **IaC configs** | Dockerfile, Terraform, Kubernetes manifests, Helm, CloudFormation |
| **Cloud config** | Live AWS/GCP/Azure resources for real-time misconfiguration detection |

## Install

```bash
brew install trivy
apt install trivy
docker pull aquasec/trivy
```

## Core Commands

```bash
trivy image python:3.10-slim                  # scan a Docker image
trivy image --severity HIGH,CRITICAL nginx    # filter by severity
trivy fs .                                    # scan local filesystem
trivy fs . --scanners vuln,secret,config      # vuln + secrets + IaC in one pass
trivy config ./infrastructure/               # IaC misconfiguration only
trivy image --format json -o trivy.json nginx # JSON output for CI
```

---

# Trivy — Container Image Scanning

## Why OS-Level CVEs Matter

Your application code may be perfectly secure — but the **base image** ships with vulnerable OS libraries. Attackers target these to gain a foothold inside the container.

```bash
$ trivy image nginx:1.24

nginx:1.24 (debian 11.8)

Total: 28  (CRITICAL: 2, HIGH: 6, MEDIUM: 12, LOW: 8)

CVE-2023-38545  CRITICAL
  Library: curl 7.88.1
  Title:   curl: heap buffer overflow in SOCKS5 proxy handshake
  Fixed:   curl >= 8.4.0

CVE-2023-44487  HIGH
  Library: nghttp2 1.52.0
  Title:   HTTP/2 rapid reset attack (DDOS amplification)
  Fixed:   nghttp2 >= 1.57.0
```

## Best Practices

- Use a minimal base image: `python:3.11-slim` or `distroless` instead of full Debian
- Pin to a specific digest: `FROM nginx@sha256:abc123` — not a floating tag
- Scan in your container build pipeline — block image pushes on CRITICAL findings

---

# Trivy — Dockerfile IaC Scanning

## Vulnerable Dockerfile

```dockerfile
FROM ubuntu:20.04          # old base — many accumulated CVEs

RUN apt-get install -y curl python3
ADD . /app                  # ADD vs COPY — security concern
RUN pip install -r requirements.txt

USER root                   # never run as root in a container
EXPOSE 8080
CMD ["python3", "/app/app.py"]
# no HEALTHCHECK defined
```

## Trivy Output

```
$ trivy config Dockerfile

HIGH    DS002   Specify a non-root USER  (line 8)
MEDIUM  DS026   No HEALTHCHECK defined
MEDIUM  DS005   Use COPY not ADD for local files  (line 5)
```

## Fixed Dockerfile

```dockerfile
FROM python:3.11-slim               # minimal, up-to-date base

COPY . /app                         # COPY not ADD
WORKDIR /app
RUN pip install -r requirements.txt

RUN useradd -m appuser
USER appuser                        # non-root user

HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1
CMD ["python3", "app.py"]
```

---

# Trivy — Terraform Misconfiguration

```hcl
# vulnerable.tf
resource "aws_s3_bucket" "data" {
  bucket = "company-sensitive-data"
}

resource "aws_s3_bucket_acl" "data" {
  acl = "public-read"           # everyone on the internet can read this
}

resource "aws_security_group_rule" "ssh" {
  type        = "ingress"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]  # SSH open to the entire internet
}
```

```bash
$ trivy config ./terraform

CRITICAL  AVD-AWS-0086  S3 bucket has public access ACL — anyone can read your data
HIGH      AVD-AWS-0107  Security group allows SSH from any IP (0.0.0.0/0)
```

> Trivy checks Terraform **before you run `terraform apply`** — catch misconfigs before they reach cloud infrastructure.

---

<!-- _class: divider -->

# OWASP Noir
## Attack Surface Discovery

---

# OWASP Noir — What It Does

Statically parses your source code to enumerate **every API endpoint and entry point** the application exposes.

- Understands 15+ frameworks: Rails, Django, FastAPI, Flask, Express, Spring, Laravel, Gin, Echo, and more
- Output: every URL, HTTP method, parameters, and source file location

## Why Attack Surface Discovery?

- Before you test an application, you need a **complete map** of where it can be attacked
- Manual route enumeration in large codebases takes hours — Noir does it in seconds
- Use cases: pentest preparation, threat modelling, API governance, DAST tool input

## Install and Run

```bash
gem install noir
docker pull ghcr.io/owasp-noir/noir

noir -b .                                 # scan current directory
noir -b . -u http://localhost:8080        # annotate with base URL
noir -b . --format json -o surface.json  # JSON output
noir -b . --format markdown              # Markdown report
```

---

# OWASP Noir — FastAPI Example

## Source Code

```python
# main.py
from fastapi import FastAPI, Depends
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()
oauth2 = OAuth2PasswordBearer(tokenUrl="token")

@app.get('/api/users/{user_id}')
def get_user(user_id: int):          # no auth — bug!
    return db.get_user(user_id)

@app.post('/api/admin/reset')
def reset(token: str = Depends(oauth2)):   # auth present
    return admin.reset()

@app.get('/debug/env')
def debug():                         # should NOT be in production
    return dict(os.environ)
```

## Noir Output

```
Endpoint: GET  /api/users/{user_id}   Params: user_id (path)  Auth: none  ← FLAG
Endpoint: POST /api/admin/reset       Params: token (header)  Auth: OAuth2
Endpoint: GET  /debug/env             Params: none             Auth: none  ← FLAG
```

**`/api/users/{user_id}`** — no auth + arbitrary `user_id` = IDOR vulnerability  
**`/debug/env`** — exposes all environment variables including secrets

---

<!-- _class: divider -->

# Session 9
## You Now Have Seven Tools.
## What Is the Problem?

---

<!-- _class: alarm -->

# Life With Seven Separate Tools

## What You Just Learned to Do

Run Semgrep · Run CodeQL · Run Gitleaks · Run OSV-Scanner · Run Syft · Run Trivy · Run OWASP Noir

## Now Try to Answer This One Question

> **"How secure is our codebase right now?"**

You have **7 files** in 7 different formats. You have duplicates — the same CVE in 3 different outputs. You have no idea which findings are real vs noise. You have no history.

| The Real Cost | Number |
|---------------|--------|
| Different output formats | **7** |
| False positive rate across combined SAST tools | **50–70%** |
| Minutes per finding to triage manually | **3–5** |
| Shared context between tools | **0** |

## And This Is Just One Repository

Most teams manage 10, 50, even hundreds of repos. Every repo needs the same 7 commands, same manual merge, same triage. Security debt compounds invisibly.

---

# What Would the Ideal Solution Do?

If you could design the perfect security workflow, it would:

- Run all seven tools you already know — no new agents to learn
- Give you **one place** to see everything — one finding schema, one severity scale, one history
- **Cut through the noise** — automatically label false positives so you see only real issues
- Fit into your existing workflow — trigger on every commit, post results to PRs, block on Critical
- Work for one repo or one thousand — scale without more manual work
- Let you **prove** security posture is improving over time

## That Is Exactly the Problem We Decided to Solve

> We spent months running these same seven tools in production.  
> We hit every one of these friction points ourselves.  
> So we built the layer that connects them.

---

<!-- _class: divider -->

# Introducing
# The DevSecOps Platform
## by DeepTrustxAI

---

# The DevSecOps Platform — What It Does

A managed platform that orchestrates all seven open-source scanners — **automatically, in parallel, on any codebase**.

## The Three Things It Does That You Cannot Do in a Weekend

**1. Normalisation + Deduplication**
Every finding from every tool is mapped to a common schema. The same CVE appearing in three tools shows up **once** — with a corroboration score showing how many tools agreed.

**2. AI-Powered Triage**
An LLM reads each finding alongside its code context and CWE definition. Output: a verdict (actionable / noise) and a confidence score between 0.0 and 1.0. When uncertain, defaults to actionable — no real bug is silently dropped.

**3. Persistent History**
Every scan is stored. You can see whether your security posture is improving sprint by sprint, and which findings are staying open too long.

## Before vs. After

| | Manual (7 tools) | Platform |
|--|-----------------|---------|
| Time to first actionable finding | 45+ minutes | **< 5 minutes** |
| False positive rate | 50–70% | **~15–20%** after AI triage |
| Output formats to handle | 7 | **1** unified schema |
| Scan history | None | **Full history + trending** |

---

# Who It Is For — and Why Now

## Three Audiences, One Platform

**Development teams** — security feedback on every PR, findings post as inline review comments, block merges on Critical automatically

**AppSec engineers** — stop triaging, start fixing. Manage vulnerability backlogs across dozens of repos from one dashboard. Export SARIF to JIRA or GitHub Security natively.

**Engineering leaders** — security posture dashboard: confirmed open vulnerabilities by severity, trending over time. SBOM generation at every release for SOC 2 / ISO 27001 / US EO 14028 compliance.

## Why the Market Timing Is Right

- **US EO 14028** — SBOM mandatory for federal software suppliers
- **EU Cyber Resilience Act** — security requirements for all connected products in Europe
- **RBI / SEBI India** — proactive scanning mandated for the BFSI sector
- **3.4 million** unfilled cybersecurity roles — automation is the only way to scale

## Get Started

> The scanners are free and open-source — everything you learned today.  
> The intelligence layer on top of them is the product.

**`deeptrustxai.com`  ·  `contact@deeptrustxai.com`**

---

# Workshop Complete — What You Can Do Right Now

| Tool | Action You Can Take Today |
|------|--------------------------|
| **Semgrep** | Run `p/owasp-top-ten` on any project in under 60 seconds |
| **CodeQL** | Enable free code scanning on any public GitHub repo |
| **Gitleaks** | Add a pre-commit hook — stop secrets before they are committed |
| **OSV-Scanner** | Scan your lockfile right now — you may already have Critical CVEs |
| **Syft** | Generate an SBOM for your most important project this week |
| **Trivy** | Scan your production container image — how many OS CVEs? |
| **OWASP Noir** | Map the attack surface of a project you own — find the unauth routes |

## Resources

- Workshop repo: `github.com/deeptrustxai/devsecops-workshop`
- Platform early access: `deeptrustxai.com`
- Contact: `workshop@deeptrustxai.com`
- PortSwigger Web Security Academy (free): `portswigger.net/web-security`

---

<!-- _class: divider -->

# Thank You

## "Security is not a product, but a process."
### — Bruce Schneier

**deeptrustxai.com  ·  workshop@deeptrustxai.com**