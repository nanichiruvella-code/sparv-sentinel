<div align="center">

<img src="assets/sparv-logo.jpg" alt="SPARV AI" width="140" />

# SPARV AI

### AI-Powered Web Application Security Assessment Platform

*AI plans. Code verifies. Humans stay in control.*

`Authorized use` · `Non-destructive` · `Evidence-backed findings` · `CWE · OWASP · CVSS` · `Runs offline`

</div>

---

> **This is the public overview of SPARV AI.** The product source code is **proprietary and
> not published here.** If you'd like a demo, a trial, or licensing details, see
> **[Get in touch](#-get-in-touch)** below.

---

## What is SPARV AI?

SPARV AI is a full-stack platform that runs **authorized** web-application security
assessments end to end. You give it a target you own or are permitted to test; it performs
bounded reconnaissance, uses an LLM to select the relevant security knowledge, executes
typed, **non-destructive** checks, validates every finding with reproducible evidence, and
generates audit-ready **JSON / HTML / PDF** reports mapped to **CWE, OWASP and CVSS**.

It is built on one simple, auditable principle:

> **AI plans, code verifies.** The model reasons and orchestrates; deterministic code
> produces the evidence. SPARV never declares a vulnerability on the model's word alone — a
> finding is only *confirmed* when a check produced reproducible proof.

> ⚠️ **Authorized use only.** SPARV is designed to assess systems you own or have explicit
> written permission to test. Every assessment requires an authorization confirmation, and
> the engine refuses out-of-scope, private, and cloud-metadata targets by default.

---

## ✨ Key capabilities

- **Guided, fully-automated pipeline** — scope validation → recon → skill selection →
  execution → evidence validation → AI review → reporting, with **live progress** streamed
  to the dashboard.
- **Broad, non-destructive detection** across the modern web-app attack surface, including:
  - **Injection** — SQLi (error / boolean / time-based blind), XSS (reflected / stored /
    DOM), SSTI, command injection, path traversal / LFI, CRLF, host-header, NoSQL / LDAP /
    XXE.
  - **Access control** — IDOR / BOLA (including cross-user & UUID), privilege escalation,
    broken object/function-level authorization.
  - **Business logic** — mass-assignment, price tampering, step-skipping, replay, race
    conditions.
  - **Configuration & transport** — CORS, cookies, security headers, TLS, JWT, CSRF, open
    redirect, weak session IDs, rate limiting, debug/admin exposure, cache control.
  - **Exposure & intelligence** — sensitive/excessive data exposure, error disclosure,
    SSRF, file-upload abuse, GraphQL/API abuse, and CVE/SCA intelligence.
- **Authenticated (grey-box) scanning** — form-login, cookie, or bearer, to reach surface
  behind a login. Credentials are used **in memory only** — never stored or shown in reports.
- **Gated, non-destructive exploit validation** — off by default and double-gated;
  confirms blind findings with boolean/timing differentials and out-of-band proofs without
  causing damage.
- **Runs offline by default** — with no external API key, SPARV uses a local model, so it
  works fully on your own hardware with no data leaving your environment.

---

## 💼 Use cases

| For | What SPARV does |
|-----|-----------------|
| **In-house AppSec teams** | Continuous, repeatable, authorized assessments of your own apps, every finding tracked to remediation. |
| **Penetration testers** | Automates the broad, repetitive coverage so human testers focus on business-logic and chained exploits — with evidence ready to export. |
| **CI/CD security gate** | Runs in your pipeline, emits **SARIF**, and fails the build when new findings cross a severity threshold. |
| **Continuous monitoring** | Scheduled rescans with alerting (Slack / Jira / SIEM) when new issues appear or a fix regresses. |
| **Compliance** | OWASP / PCI-DSS / ISO 27001 / CERT-In mapped reports with reproducible evidence for audits. |
| **Security education** | A bundled, deliberately-vulnerable lab app to learn the tool and validate detections safely. |

---

## 🧠 How it works

```
 Target URL
     │
     ▼
 Scope validation ──▶ Recon ──▶ Skill selection ──▶ Execution ──▶ Evidence
 (SSRF guard)         (bounded)   (AI + fallback)    (typed checks)  validation
                                                                        │
                                            Reports  ◀── AI review ◀─────┘
                                       (JSON / HTML / PDF,
                                        CWE · OWASP · CVSS)
```

- **AI plans the work; code proves it.** The model selects which security *skills* apply
  and explains the evidence — but a finding is only *confirmed* when deterministic code
  reproduces it. Speculation is capped and never reported as high severity.
- **Knowledge is separate from code.** Security methodology lives in human-readable
  *skill* definitions; the engine maps each one to a fixed registry of safe, typed checks.
  Anything the engine can't automatically prove is clearly flagged as *requires manual
  verification* — never pretended complete.

---

## 🛡️ Safety by design

Security is enforced at the transport layer, not left to good intentions:

- **Scope lock** — the target scope is fixed at creation and enforced on *every* request,
  including each redirect hop.
- **SSRF guard** — private, loopback, link-local, reserved and cloud-metadata addresses are
  blocked by default.
- **Non-destructive by default** — checks use safe, benign probes; active exploitation is
  gated, non-destructive, or reported as *requires authorized manual testing*.
- **Prompt-injection resistant** — target and skill content reach the model as clearly
  delimited untrusted *data*; model output is schema-validated against the real registries.
- **Secret redaction** — tokens, bearer/JWT values and sensitive headers are scrubbed from
  logs, evidence and reports.

---

## 🧩 Technology

| Layer | Technology |
|-------|-----------|
| Backend API | Python · FastAPI · Uvicorn (ASGI) |
| Persistence | SQLAlchemy (async) · SQLite / PostgreSQL |
| Auth | Local users (bcrypt) + JWT |
| LLM providers | Anthropic · OpenAI-compatible · Google Gemini · local Ollama — pluggable, with a deterministic fallback |
| HTTP engine | Async HTTP behind a scope + SSRF guard |
| Headless crawl | Playwright + Chromium (optional, for SPA/JS rendering) |
| Reporting | HTML · PDF · JSON |
| Frontend | React · TypeScript · Vite · Tailwind CSS |
| Delivery | Docker + docker-compose |

**Reporting & integrations:** audit-ready JSON / HTML / PDF reports (every finding carries
CWE, OWASP and CVSS); SARIF for CI; SSRF-guarded, signed webhooks to Slack, Jira,
ServiceNow or SIEM; a tamper-evident evidence chain.

---

## 📬 Get in touch

Interested in a **demo**, a **trial**, or **licensing** SPARV AI for your team?

> ### 📧 **[nanichiruvella@gmail.com](mailto:nanichiruvella@gmail.com)**

Reach out with a short note about your use case and I'll get back to you. Whether you're an
in-house AppSec team, a pentesting firm, or evaluating it for a CI/CD security gate, I'm
happy to walk you through it.

---

## 📄 License & intent

SPARV AI is **proprietary software.** This repository is a public overview only; the source
code is not included and is provided to licensed users under separate terms.

SPARV is intended **solely for authorized security assessment, research, and education.**
You are responsible for ensuring you have explicit permission to test any target.

<div align="center">

---

**SPARV AI** — AI plans, code verifies.

</div>
