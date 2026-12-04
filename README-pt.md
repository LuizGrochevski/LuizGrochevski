# Luiz Felipe Grochevski

**Mobile Developer @ RP Info · Java / Spring Boot · Flutter · React Native · AppSec**

🇧🇷 **Português** · [🇺🇸 English](./README.md)

Transformo estudo em software real: começo por uma pergunta técnica concreta e termino com ferramentas testadas e utilizáveis.

> **Foco atual:** desenvolvimento mobile profissional enquanto me especializo em **Application Security**, sobre uma base de backend em Java/Spring Boot.

<div align="center">
  <a href="https://www.linkedin.com/in/luiz-felipe-grochevski"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.coursera.org/professional-certificates/google-cybersecurity"><img src="https://img.shields.io/badge/Study-Google%20Cybersecurity-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Cybersecurity" /></a>
  <img src="https://img.shields.io/badge/OS-Linux-A81D33?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
</div>

## Sobre mim

- **3+ anos** desenvolvendo e mantendo aplicações backend e mobile.
- Atualmente **Mobile Developer na RP Info** (React Native).
- Base de backend em **Java, Spring Boot, PostgreSQL e APIs REST**, além de apps Flutter para Android, iOS e web.
- Desenvolvo **ferramentas de segurança em Rust**: SAST, testes de segurança de APIs, detecção de secrets, network scanning e honeypots.
- Engenharia de Software — Universidade Positivo · Google Cybersecurity Certificate (em andamento).

## Tecnologias

| Área | Principal | Em desenvolvimento |
| :--- | :--- | :--- |
| **Linguagens** | Java, Rust, Dart, JavaScript/TypeScript | Python |
| **Frameworks** | Spring Boot, Quarkus, Flutter, React Native | FastAPI |
| **Segurança** | OWASP Top 10, SAST, SARIF, Nmap, SQLMap | Threat modeling, segurança de APIs |
| **Fundamentos** | REST, HTTP, TCP/IP, sockets | Sistemas assíncronos |
| **Ferramentas** | Linux, Git, Docker, Maven, Gradle | Termux / Android |

## Projetos em destaque

### 🔐 Application Security

```text
javasast-rs ──► plugins Maven / Gradle ──► JSON · Markdown · SARIF
     ▲
insecure-java-lab (alvo de teste)

apisec-rs · secretscan-rs · secure-transaction-api · pqc-scan
```

- **[javasast-rs](https://github.com/LuizGrochevski/javasast-rs)** — SAST para Java com 12 regras OWASP, saída SARIF, baseline e integração com Maven/Gradle.
- **[javasast-maven-plugin](https://github.com/LuizGrochevski/javasast-maven-plugin)** / **[javasast-gradle-plugin](https://github.com/LuizGrochevski/javasast-gradle-plugin)** — executam o javasast-rs durante o build.
- **[insecure-java-lab](https://github.com/LuizGrochevski/insecure-java-lab)** — código Java deliberadamente vulnerável, usado como alvo de testes.
- **[secure-transaction-api](https://github.com/LuizGrochevski/secure-transaction-api)** — API Spring Boot com AppSec by design: transferências estilo PIX, MFA antes da execução, proteção contra IDOR e log de auditoria.
- **[apisec-rs](https://github.com/LuizGrochevski/apisec-rs)** — testes de segurança de APIs a partir de specs OpenAPI: autenticação quebrada, IDOR/BOLA, headers ausentes, rate limiting.
- **[secretscan-rs](https://github.com/LuizGrochevski/secretscan-rs)** — scanner de secrets em código e histórico Git, com detecção por entropia e hook de pre-commit.
- **[pqc-scan](https://github.com/LuizGrochevski/pqc-scan)** — audita endpoints TLS e certificados em busca de criptografia vulnerável a computação quântica.

### 🌐 Network Security

```text
Sentinel-RS (scan) → netwatch-api (orquestra) → cve-lookup (CVEs) → netwatch-dashboard / netwatch-mobile
                            ▲
       traprs (detecção de ataques, envia alertas via webhook)
```

- **[Sentinel-RS](https://github.com/LuizGrochevski/Sentinel-RS)** — scanner assíncrono em Rust: TCP/UDP/SYN scanning, 64+ fingerprints de serviços, TLS/JA3S e saída Nmap XML.
- **[netwatch-api](https://github.com/LuizGrochevski/netwatch-api)** — API FastAPI + JWT que orquestra o Sentinel-RS e expõe histórico de scans e relatórios.
- **[netwatch-dashboard](https://github.com/LuizGrochevski/netwatch-dashboard)** (React + Vite) · **[netwatch-mobile](https://github.com/LuizGrochevski/netwatch-mobile)** (React Native / Expo) — clientes web e mobile.
- **[cve-lookup](https://github.com/LuizGrochevski/cve-lookup)** — CLI em Python para consulta à NVD com matching CPE e severidade CVSS.
- **[traprs](https://github.com/LuizGrochevski/traprs)** — honeypot TCP (SSH/HTTP/HTTPS) com alertas por threshold, webhooks e dashboard WebSocket em tempo real.

## O que eu busco

Vagas de Backend ou AppSec onde engenharia segura por design faça diferença. Aberto a posições **remotas**, no Brasil ou internacionalmente.

## Contato

<a href="https://www.linkedin.com/in/luiz-felipe-grochevski"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:luizfelipegrochevski@gmail.com"><img src="https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
