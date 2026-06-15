---
marp: true
theme: deeptrustxai
paginate: true
---

<!-- _class: cover -->

# Open Source Security Tools Workshop
## Introduction — Why Security Is Not Optional

**DeepTrustxAI Pvt Ltd** · June 2026 · Chennai

---

<!-- _class: alarm -->

# December 2021 — The Day the Internet Broke

On December 9, 2021, a single researcher posted a tweet. Within 24 hours, over **100 exploit attempts per minute** were being recorded against every major organisation on the planet.

The vulnerability was called **Log4Shell**. It lived inside Log4j — a small Java logging library so common that almost no one even knew they were using it.

> **Amazon. Apple. Twitter. Tesla. The US government.** Millions of servers worldwide were exposed — not because anyone wrote bad code, but because of a dependency they had forgotten about.

## What Made It So Devastating

- **CVSS Score: 10.0** — the maximum possible. Remote code execution. Zero authentication required.
- **Exposure window:** the vulnerability had existed undetected for **8 years** before anyone found it
- **Remediation time:** organisations with no SBOM spent *days* just figuring out if they were affected — others knew in *hours*
- **Total impact:** estimated hundreds of millions of dollars in emergency response costs globally

### The Question That Should Keep Every Developer Awake

> Do you know every library inside your software right now?  
> Could you answer that question in one hour if a critical CVE dropped tonight?

---

# It Is Getting Worse, Not Better

## The Breach Numbers

| Metric | Figure |
|--------|--------|
| Average cost of a data breach (2024) | **$4.88 million** |
| Breaches involving the application layer | **83%** |
| Average time to *detect* a breach | **194 days** |
| Average time to *contain* it after detection | **+64 more days** |
| Unfilled cybersecurity roles globally | **3.4 million** |

## Three Attacks You Should Know

- **Equifax (2017)** — 147 million people's financial records exposed. Root cause: an unpatched Apache Struts library sitting unnoticed for 78 days *after the patch was available*.

- **SolarWinds (2020)** — attackers compromised the build pipeline itself. Malicious code was signed and shipped to 18,000 organisations including US government agencies. No one noticed for months.

- **XZ Utils (2024)** — a backdoor embedded in a compression library used by virtually every Linux system. Discovered by accident because one engineer noticed SSH was **500ms slower than usual**.

---

<!-- _class: alarm -->

# Security Failures Have Real Human Consequences

## The WannaCry Ransomware Attack — May 2017

WannaCry ransomware exploited a known Windows vulnerability. A patch had been available for **two months**.

In 24 hours, **230,000 computers across 150 countries** were encrypted.

The UK's National Health Service was hit hardest:

- Hospitals **cancelled 19,000 appointments**
- Ambulances were **diverted** from affected hospitals
- Patients in need of emergency care were **turned away** because doctors could not access their records
- **People died** — not because of a sophisticated nation-state weapon, but because a patch was not applied

## What This Means for You as a Developer

The code you write and ship today will run in production for **years**. Vulnerabilities you introduce now will be discovered later — possibly much later.

- A SQL injection left in a login form
- A hardcoded API key committed to a repo three years ago
- A dependency pinned to an old version and forgotten about

> **Most breaches are not caused by sophisticated zero-day exploits.**  
> They are caused by known vulnerabilities that were never fixed.  
> The tools to find them exist. The problem is not using them.

---

# Think Like an Attacker

## What an Attacker Sees When They Look at Your Application

They do not see features and user stories. They see **entry points**.

Every input field is a potential injection. Every API endpoint is a potential access control bypass. Every dependency is a potential CVE waiting to be weaponised.

## The OWASP Top 10 — The Attacker's Shopping List

| # | Category | What They Are Looking For |
|---|----------|--------------------------|
| A01 | Broken Access Control | Can I reach another user's data? |
| A02 | Cryptographic Failures | Is sensitive data encrypted, or just hidden? |
| A03 | Injection | Can I make the database execute my commands? |
| A05 | Misconfiguration | Default password? Open S3 bucket? Debug endpoint in prod? |
| A06 | Vulnerable Components | A known CVE in a library you forgot you were using? |
| A07 | Authentication Failures | Weak passwords? Session tokens leaking? |

## Reconnaissance Is Automated

> Attackers run the same kind of scanners you will run today — except they are looking for weaknesses to **exploit**, not **fix**.  
> Your application is being probed right now. The question is whether you find the holes before they do.

---

# The Opportunity in Front of You

## Security Is the Fastest-Growing Field in Software

- **3.4 million** unfilled cybersecurity roles globally — demand is structural, it will not close through hiring alone
- In India, AppSec engineers command a **20–40% salary premium** over equivalent SWE roles
- Bug bounty hunters earned over **$300 million in 2023** through HackerOne and Bugcrowd alone

## The Shift That Is Happening Right Now

| Then (5 years ago) | Now |
|-------------------|-----|
| Enterprise security tooling cost $100,000s/year | Semgrep, CodeQL, Trivy are **free and open-source** |
| Required a dedicated security team to operate | Any developer can run them in under 5 minutes |
| Results took weeks from a pentest firm | Results appear on every commit, automatically |

## Regulatory Pressure Is Making This Non-Optional

- **US Executive Order 14028** — SBOM mandatory for federal software suppliers
- **EU Cyber Resilience Act** — security requirements for all connected products sold in Europe
- **RBI / SEBI India** — proactive scanning mandated for the BFSI sector

> The barrier is no longer cost — it is **knowledge**. That is what today is about.

---

# What We Cover in This Workshop

## Three Parts, Building on Each Other

**Part 1 — Static Analysis (Semgrep + CodeQL)**
How to inspect code for vulnerabilities before it runs. You will trace a real SQL injection from a user's browser to a database query.

**Part 2 — Secrets, Dependencies and Supply Chain (Gitleaks + OSV-Scanner + Syft)**
How attackers find credentials you forgot you committed years ago. How to know if a library you use today has a CVE. How Syft would have told you in minutes whether you were affected by Log4Shell.

**Part 3 — Infrastructure, Attack Surface and the Platform (Trivy + OWASP Noir)**
How to find misconfigurations in Docker images and Terraform before they reach production. How to map every entry point in an application the way an attacker would.

## By the End of Today

- You will have personally found real vulnerabilities in a real application using the same tools used at Google, Microsoft, and every major bank
- You will understand how WannaCry spread — and how OSV-Scanner in your CI pipeline would have flagged the vulnerable component before it shipped
- You will never look at a login form, an API endpoint, or a `requirements.txt` the same way again

## Getting Started

All labs run in **GitHub Codespaces** — open a browser, start working, nothing to install.

**`github.com/deeptrustxai/devsecops-workshop`**

---

<!-- _class: divider -->

# Let's Begin.

## Your code is being scanned by someone right now.  
## Make sure it's you.