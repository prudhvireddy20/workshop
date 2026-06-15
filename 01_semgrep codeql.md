---
marp: true
theme: deeptrustxai
paginate: true
---

<!-- _class: cover -->

# Part 1 — Static Analysis
## Semgrep and CodeQL

**DeepTrustxAI DevSecOps Workshop** · Module 1

---

<!-- _class: divider -->

# Module 1
## Static Analysis with Semgrep and CodeQL

---

# What Is Static Analysis?

Static analysis inspects source code **without running the program** — catching bugs before they ship.

> Finding a vulnerability at the keyboard costs $10 to fix.  
> The same vulnerability in production costs $10,000+.

## Two Tools, Two Philosophies

| | **Semgrep** | **CodeQL** |
|--|-------------|------------|
| Approach | Pattern matching on the AST | Semantic data-flow analysis |
| Build required? | ✅ No | ❌ Yes (compiled languages) |
| Speed | Seconds | Minutes |
| Finds cross-function flows? | Limited | ✅ Yes |
| Best for | Real-time dev feedback, custom patterns | PR gates, deep vulnerability detection |

## Target App for All Labs

**OWASP WebGoat** — a deliberately insecure Java/Spring application

```bash
git clone https://github.com/WebGoat/WebGoat
docker compose up   # runs on http://localhost:8080
```

---

<!-- _class: divider -->

# Semgrep
## Pattern-Based Static Analysis

---

# Semgrep — How It Works

Semgrep parses source code into an **Abstract Syntax Tree (AST)** then matches rule patterns against it.

Unlike `grep`, it understands code structure — it matches a pattern regardless of whitespace, variable names, or argument order.

## The Rule Anatomy

```yaml
rules:
  - id: my-rule-id
    pattern: cursor.execute("..." + $INPUT)   # pattern that must match
    message: Possible SQL injection via string concatenation
    languages: [python]
    severity: ERROR
    metadata:
      cwe: CWE-89
      confidence: HIGH
```

## Pattern Primitives

- **`$X`** — matches any single expression or identifier (metavariable)
- **`...`** — matches zero or more statements or arguments (ellipsis)
- **`pattern-not:`** — excludes matches — use to suppress sanitised code paths
- **`pattern-inside:`** — anchors to a code block, e.g. inside a specific function

---

# Semgrep — Supported Languages (30+)

| Category | Languages |
|----------|-----------|
| General purpose | Python, Java, JavaScript, TypeScript, Go, Ruby, Rust, C, C++, C#, Kotlin, Scala |
| Web / template | PHP, HTML, JSX, TSX, Vue, Dockerfile, YAML, JSON, Terraform, HCL |
| Mobile | Swift, Kotlin (Android), Objective-C |
| Emerging | Apex (Salesforce), Elixir, Bash, generic (any text) |

## Language Matters for Rule Selection

- Rules are language-specific — a Python rule will not run on Java files
- Some rules are framework-specific: Django ORM, Spring MVC, Express.js
- Use `--config=auto` and Semgrep auto-detects your languages

```bash
semgrep --config=auto --dryrun .    # shows rules + languages without scanning
semgrep --show-supported-languages  # full list
```

---

# Semgrep — Rule Registry and Packs

**`semgrep.dev/r`** — a public registry of 5,000+ community and official rules, browsable by language, CWE, and OWASP category.

## Key Rule Packs

| Pack | Coverage |
|------|----------|
| `p/owasp-top-ten` | All 10 OWASP categories across major languages |
| `p/secrets` | Hardcoded API keys, tokens, connection strings |
| `p/java` | Spring, JDBC, Log4j, Java security rules |
| `p/python` | Django, Flask, SQLAlchemy, subprocess injection |
| `p/javascript` | XSS, prototype pollution, eval injection, React |

## Running Packs

```bash
semgrep --config=p/owasp-top-ten .
semgrep --config=p/java .
semgrep --config=p/python --config=p/javascript .   # combine packs
semgrep --config=p/secrets . --json -o secrets.json
```

---

# Semgrep — Custom Rule Databases from GitHub

Beyond the official registry, hundreds of GitHub repos publish Semgrep rules. You can point Semgrep at **any local folder** of YAML rule files.

## Example: Trail of Bits Rules

```bash
# Clone the database
git clone https://github.com/trailofbits/semgrep-rules  tob-rules

# Run it against your code
semgrep --config ./tob-rules/python .
```

## Example: GitLab Secure Rules

```bash
git clone https://gitlab.com/gitlab-org/security-products/semgrep-rules  gitlab-rules

semgrep --config ./gitlab-rules --json --output report.json  /your/project
```

## Your Own Internal Rules

```bash
# rules/ directory in your repo — version-controlled security policy
semgrep --config ./rules .
```

```yaml
# Example internal rule: no-md5.yaml
rules:
  - id: no-md5
    pattern: hashlib.md5(...)
    message: Use SHA-256 instead of MD5
    languages: [python]
    severity: WARNING
```

---

# Semgrep — SQL Injection Example

## Vulnerable Code

```python
# bad.py — SQL injection via string concatenation
import sqlite3

def get_user(username):
    conn = sqlite3.connect('app.db')
    cur  = conn.cursor()
    query = "SELECT * FROM users WHERE name='" + username + "'"
    #                                             ^ untrusted input
    cur.execute(query)   # BUG: SQL injection here
    return cur.fetchall()
```

## Semgrep Output

```
bad.py
  Rule    : python.sqli.sqli-string-concat
  Line    : 6
  Severity: ERROR
  CWE     : CWE-89
  Message : Possible SQL injection via string concatenation
```

## The Fix — Parameterised Query

```python
# good.py — safe
def get_user(username):
    conn = sqlite3.connect('app.db')
    cur  = conn.cursor()
    query = "SELECT * FROM users WHERE name = ?"   # ? = placeholder
    cur.execute(query, (username,))                # input bound separately
    return cur.fetchall()
```

---

# Lab — Write a Custom Semgrep Rule

## Scenario

Your team uses a logging function `log_sensitive()` that should **never** receive raw password fields. No registry rule covers this internal pattern.

## The Pattern to Catch

```python
# These should be flagged
log_sensitive(user.password)
log_sensitive(request.POST['password'])

# This is fine
log_sensitive(user.username)
```

## Your Rule (complete in the lab)

```yaml
rules:
  - id: no-log-password
    patterns:
      - pattern: log_sensitive($X)
      - pattern-either:
          - pattern: log_sensitive($OBJ.password)
          - pattern: log_sensitive($D['password'])
    message: Do not log raw password fields
    languages: [python]
    severity: ERROR
```

```bash
semgrep --config ./no-log-password.yaml test_cases/
```

> 💡 Test rules interactively at **semgrep.dev** — paste code and see matches in the browser.

---

<!-- _class: divider -->

# CodeQL
## Semantic Data-Flow Analysis

---

# CodeQL — How the Database Is Built

CodeQL does **not** scan raw source. It first compiles your code into a relational database, then runs queries against it.

## Step 1 — Create the Database

```bash
# Java (requires a successful build)
codeql database create webgoat-db \
  --language=java \
  --command='mvn clean package -DskipTests' \
  --source-root=./WebGoat

# Python / JavaScript (no build needed)
codeql database create myapp-db --language=python
codeql database create myapp-db --language=javascript
```

## Step 2 — Run Queries

```bash
codeql database analyze webgoat-db \
  --format=sarif-latest \
  --output=results.sarif \
  java-security-extended.qls
```

## Step 3 — View Results

Upload the `.sarif` file to GitHub or open with the CodeQL extension in VS Code. Each finding shows the **full data-flow path** from source to sink.

---

# CodeQL — Supported Languages

| Language | Frameworks Covered |
|----------|--------------------|
| **Java / Kotlin** | Spring MVC, JDBC, Log4j, Android, Jakarta EE |
| **JavaScript / TypeScript** | Node.js, React, Express, Next.js, async code |
| **Python** | Django, Flask, SQLAlchemy, subprocess |
| **C / C++** | Buffer overflows, use-after-free, format strings |
| **C#** | ASP.NET Core, deserialization, path traversal |
| **Go** | net/http handlers, SQL drivers, command injection |
| **Ruby** | Rails — mass assignment, SQL injection, XSS |
| **Swift** | iOS — insecure data storage, communication |

## Three Query Suites Per Language

| Suite | Purpose |
|-------|---------|
| `language-code-scanning.qls` | Fast, high-confidence — GitHub default |
| `language-security-extended.qls` | Broader — more rules, some more FPs |
| `language-security-and-quality.qls` | Security + code quality rules |

---

# CodeQL — Source and Sink Analysis

## Core Concept

- **Source** — where untrusted data enters: `req.getParameter()`, `request.GET`, file input, env vars
- **Sink** — dangerous operation that must not receive untrusted data: `Statement.execute()`, `subprocess.run()`, `res.send()`
- CodeQL traces **every possible data-flow path** from every source to every sink
- If a path exists with **no sanitiser** in between → it reports a finding

## Vulnerable Java Example (Sink Reached)

```java
public void doGet(HttpServletRequest req, HttpServletResponse res) {

    String user = req.getParameter("user");   // SOURCE: HTTP param

    String sql = "SELECT * FROM accounts "
               + "WHERE user='" + user + "'"; // untrusted data flows into SQL

    Statement st = conn.createStatement();
    st.execute(sql);                          // SINK: SQL execution — BUG
}
```

## What CodeQL Reports

```
Rule:    java/sql-injection
Source:  line 3  req.getParameter("user")
Sink:    line 7  st.execute(sql)
Path:    user → sql → st.execute
Message: Query built from user-controlled input
```

---

# CodeQL — Python: Command Injection

## Vulnerable Flask App

```python
from flask import request
import subprocess

@app.route('/ping')
def ping():
    host = request.args.get('host')    # SOURCE: URL query param
    result = subprocess.run(
        ['ping', '-c', '1', host],
        shell=True,                    # shell=True makes it exploitable
        capture_output=True)           # SINK: subprocess — BUG
    return result.stdout
```

**Attack input:** `GET /ping?host=8.8.8.8;cat /etc/passwd`

## The Fix — Allowlist Validation

```python
import re

def ping():
    host = request.args.get('host', '')
    if not re.fullmatch(r'[0-9]{1,3}(\.[0-9]{1,3}){3}', host):
        abort(400)                     # reject anything that is not a valid IP
    result = subprocess.run(
        ['ping', '-c', '1', host],
        shell=False,                   # shell=False + validated input = safe
        capture_output=True)
```

---

# CodeQL — Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| **Database build fails** | Build command fails before CodeQL can extract | Run `mvn clean install` first, confirm it passes |
| **"No source code found"** | Wrong `--source-root` or wrong `--language` flag | Check path; run `codeql resolve languages .` |
| **Empty results** | Query suite name mis-typed or wrong DB | Run `codeql database analyze --check-database mydb` |
| **Out of memory (OOM)** | Large codebase, insufficient RAM | Set `CODEQL_RAM=8192`; use GitHub Actions hosted runners (16 GB) |
| **SARIF upload fails in GitHub** | File path in workflow does not match what `analyze` wrote | Use `${{ steps.analyze.outputs.sarif-output }}` |
| **Duplicate rule ID warning** | Overlapping query suites included | Pick one suite or use `--exclude` to deduplicate |

## Checking Database Health

```bash
codeql database check-upgrade-status mydb
codeql database info mydb    # shows language, creation date, lines of code
```

---

# CodeQL — Writing Custom QL Queries

```sql
/**
 * @name Hardcoded password variable
 * @description String literal assigned to a variable named 'password'
 * @kind problem
 * @severity error
 * @id py/hardcoded-password
 */
import python

from AssignStmt a, StringLiteral s, Name target
where
  a.getATarget() = target and
  a.getValue()   = s and
  target.getId().toLowerCase().matches("%password%")
select a, "Hardcoded password in variable: " + target.getId()
```

## Running Your Custom Query

```bash
# Single .ql file
codeql database analyze mydb my-queries/hardcoded-password.ql \
  --format=sarif-latest --output=custom.sarif

# A folder of .ql files
codeql database analyze mydb my-queries/ \
  --format=sarif-latest --output=custom.sarif
```

## Key QL Concepts

- **Classes** — represent program elements: `Expr`, `MethodCall`, `Parameter`
- **Predicates** — reusable logic blocks, like functions returning relations
- **DataFlow** — `import DataFlow; from DataFlow::PathNode src, sink`
- **TaintTracking** — extends DataFlow with taint propagation through assignments

> 📖 **Learn more:** `codeql.github.com/docs/writing-codeql-queries`

---

# CodeQL — GitHub Actions Integration

```yaml
name: CodeQL
on: [push, pull_request]

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write

    steps:
      - uses: actions/checkout@v4

      - uses: github/codeql-action/init@v3
        with:
          languages: java            # or python, javascript, go, ruby...
          queries: security-extended # or path to your custom .ql files

      - uses: github/codeql-action/autobuild@v3
        # auto-detects build tool (Maven, Gradle, npm) and compiles

      - uses: github/codeql-action/analyze@v3
        # creates DB, runs queries, uploads SARIF to GitHub Security tab
```

> Results appear in **Security tab → Code scanning alerts**.  
> Each finding shows source, sink, and the full data-flow path.  
> Configure severity gate to **block PR merges** when `error`-level findings are introduced.

---

# Module 1 Summary

## Semgrep

- **Best for:** instant feedback, custom internal patterns, polyglot codebases, pre-commit hooks
- **Strength:** zero build requirement, easy rule authoring, 5,000+ rule registry
- **Weakness:** no cross-function data-flow — cannot trace a value through multiple call frames

## CodeQL

- **Best for:** finding subtle, multi-step vulnerabilities in compiled languages
- **Strength:** full data-flow and taint tracking — finds paths Semgrep and grep miss
- **Weakness:** requires build step, slower, higher RAM requirement

## Use Both Together

| When | Tool |
|------|------|
| Every commit, pre-push | Semgrep — instant, blocks obvious issues |
| Every pull request | CodeQL — deep gate, catches cross-function flows |
| Writing internal patterns | Semgrep custom rules |
| Tracing injection paths | CodeQL custom QL |

> Both output **SARIF** — combine into one GitHub Code Scanning view.

---

<!-- _class: divider -->

# Up Next
## Part 2 — Gitleaks, OSV-Scanner and Syft
### Secrets · Dependency CVEs · Software Bill of Materials