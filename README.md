# Luiz Felipe Grochevski

**Mobile Developer @ RP Info · Java / Spring Boot · Flutter · React Native · AppSec**

[🇧🇷 Português](./README-pt.md) · 🇺🇸 **English**

I turn study into real software: I start from a concrete technical question and end with tools that are tested and usable.

> **Current focus:** building mobile apps professionally while specializing in **Application Security** on top of a Java/Spring Boot backend foundation.

<div align="center">
  <a href="https://www.linkedin.com/in/luiz-felipe-grochevski"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.coursera.org/professional-certificates/google-cybersecurity"><img src="https://img.shields.io/badge/Study-Google%20Cybersecurity-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Cybersecurity" /></a>
  <img src="https://img.shields.io/badge/OS-Linux-A81D33?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
</div>

## About me

- **3+ years** building and maintaining backend and mobile applications.
- Currently a **Mobile Developer at RP Info** (React Native).
- Backend background in **Java, Spring Boot, PostgreSQL and REST APIs**, plus Flutter apps for Android, iOS and web.
- I build **security tooling in Rust**: SAST, API security testing, secret scanning, network scanning and honeypots.
- Software Engineering — Universidade Positivo · Google Cybersecurity Certificate (in progress).

## Tech stack

| Area | Main | Learning |
| :--- | :--- | :--- |
| **Languages** | Java, Rust, Dart, JavaScript/TypeScript | Python |
| **Frameworks** | Spring Boot, Quarkus, Flutter, React Native | FastAPI |
| **Security** | OWASP Top 10, SAST, SARIF, Nmap, SQLMap | Threat modeling, API security |
| **Fundamentals** | REST, HTTP, TCP/IP, sockets | Async systems |
| **Tooling** | Linux, Git, Docker, Maven, Gradle | Termux / Android |

## Featured projects

### 🔐 Application Security

```text
javasast-rs ──► Maven / Gradle plugins ──► JSON · Markdown · SARIF
     ▲
insecure-java-lab (live test target)

apisec-rs · secretscan-rs · secure-transaction-api · pqc-scan
```

- **[javasast-rs](https://github.com/LuizGrochevski/javasast-rs)** — SAST for Java with 12 OWASP rules, SARIF output, baseline support and Maven/Gradle integration.
- **[javasast-maven-plugin](https://github.com/LuizGrochevski/javasast-maven-plugin)** / **[javasast-gradle-plugin](https://github.com/LuizGrochevski/javasast-gradle-plugin)** — run javasast-rs as part of the build.
- **[insecure-java-lab](https://github.com/LuizGrochevski/insecure-java-lab)** — deliberately vulnerable Java code used as a test target.
- **[secure-transaction-api](https://github.com/LuizGrochevski/secure-transaction-api)** — Spring Boot API with AppSec by design: PIX-style transfers, MFA challenge-before-execute, IDOR protection and audit log.
- **[apisec-rs](https://github.com/LuizGrochevski/apisec-rs)** — API security tester driven by OpenAPI specs: broken auth, IDOR/BOLA, missing headers, rate limiting.
- **[secretscan-rs](https://github.com/LuizGrochevski/secretscan-rs)** — secret scanner for source code and git history, with entropy detection and a pre-commit hook.
- **[pqc-scan](https://github.com/LuizGrochevski/pqc-scan)** — audits TLS endpoints and certificates for quantum-vulnerable cryptography.

### 🌐 Network Security

```text
Sentinel-RS (scan) → netwatch-api (orchestrate) → cve-lookup (CVEs) → netwatch-dashboard / netwatch-mobile
                            ▲
       traprs (attack detection, feeds alerts via webhook)
```

- **[Sentinel-RS](https://github.com/LuizGrochevski/Sentinel-RS)** — async Rust scanner: TCP/UDP/SYN scanning, 64+ service fingerprints, TLS/JA3S and Nmap XML output.
- **[netwatch-api](https://github.com/LuizGrochevski/netwatch-api)** — FastAPI + JWT API that orchestrates Sentinel-RS and serves scan history and reports.
- **[netwatch-dashboard](https://github.com/LuizGrochevski/netwatch-dashboard)** (React + Vite) · **[netwatch-mobile](https://github.com/LuizGrochevski/netwatch-mobile)** (React Native / Expo) — web and mobile clients.
- **[cve-lookup](https://github.com/LuizGrochevski/cve-lookup)** — Python CLI for NVD lookups with CPE matching and CVSS severity.
- **[traprs](https://github.com/LuizGrochevski/traprs)** — TCP honeypot (SSH/HTTP/HTTPS) with threshold alerts, webhooks and a real-time WebSocket dashboard.

## What I'm looking for

Backend or AppSec roles where secure-by-design engineering matters. Open to **remote** positions, in Brazil or internationally.

## Contact

<a href="https://www.linkedin.com/in/luiz-felipe-grochevski"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:luizfelipegrochevski@gmail.com"><img src="https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
