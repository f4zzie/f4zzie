<p align="center">
  <img src="assets/banner.svg" alt="f4zzie: application security, API security and offensive security. I build software, investigate how applications can be abused, and engineer security controls that can be tested and verified." width="100%">
</p>

## Hi, I'm f4zzie.

**Application Security · API Security · Offensive Security**

I build software, investigate how applications can be abused, and engineer security controls that can be tested and verified.

### About

I'm a student working towards application and API security engineering. My projects are real applications and security tools: I build them, map their trust boundaries, look for the assumptions an attacker could break, fix what I find and keep the tests that prove each fix. I write up the reasoning so others can check it.

**Now:** growing APIsec from API reconnaissance towards API security testing, and preparing for HTB CPTS.

---

### Featured engineering

| Project | What it is | Security evidence |
|---|---|---|
| **[APIsec](https://github.com/f4zzie/apisecurity)**<br><sub>Python · FastAPI · Go · React</sub> | Self-hosted API reconnaissance and inventory platform. Finds endpoints from crawling, JavaScript, OpenAPI, Postman, HAR and Burp files, keeps the provenance of each one and enforces one scope policy on every outbound connection. Vulnerability testing is planned, not built yet. | [Threat model](https://github.com/f4zzie/apisecurity/blob/main/docs/threat-model.md): SSRF and DNS-rebinding defences, cloud-metadata blocking, sandboxed tools |
| **[CampusSwap](https://github.com/f4zzie/campusSwap)**<br><sub>Flutter · Firebase</sub> | Campus marketplace. Firestore rules keep profile data private, check campus email domains and fail closed, and enforce ownership on swaps, counters and notifications. | [Security assessment](https://github.com/f4zzie/campusSwap/blob/main/docs/security/assessment.md): six findings, each reproduced and fixed, with Firebase emulator tests |
| **[Soko Bei](https://github.com/f4zzie/soko-bei)**<br><sub>Kotlin · Ktor · Jetpack Compose</sub> | Crowdsourced Kenyan market prices: a Ktor API on Cassandra and MongoDB and an offline-first Android app. | [Security notes](https://github.com/f4zzie/soko-bei/blob/main/docs/security.md) and [sign-in and sync flows](https://github.com/f4zzie/soko-bei/blob/main/docs/auth-and-sync.md): hashed one-time codes, rotating refresh tokens with reuse detection |
| **[AgriTrack](https://github.com/f4zzie/agri_app)**<br><sub>PHP 8 · MariaDB · Docker</sub> | Farmer-to-buyer marketplace with versioned database migrations and end-to-end tests. | [Threat model](https://github.com/f4zzie/agri_app/blob/master/docs/security/threat-model.md), [controls](https://github.com/f4zzie/agri_app/blob/master/docs/security/security-controls.md) and [case study](https://github.com/f4zzie/agri_app/blob/master/docs/SECURITY_CASE_STUDY.md): an upload RCE found and fixed, ownership checks tested |
| **[Kite](https://github.com/f4zzie/CompilerLanguage)**<br><sub>C++20 · CMake</sub> | A statically typed teaching language with a Pratt parser, a C++20 compiler and a stack bytecode VM, built as a compiler-course team project. | Fuzz tests on the parser |

### Security research

- **[HTB Active](https://f4zzie.dev/notes/htb-writeup/active/)**: anonymous SMB → Group Policy Preferences password → Kerberoasting → Administrator, with remediation.
- **[Malware analysis](https://f4zzie.dev/category/malware-analysis/)**: PE headers, strings, Windows API use and process-injection patterns.
- **[CTF writeups](https://f4zzie.dev/writeups/)**: web, reversing, crypto, blockchain and binary exploitation.
- Team **k0mrads**: Top 10 at the I&M Bank Inter-University Cybersecurity CTF 2026.

### Technical interests

- Broken object- and function-level authorisation in APIs, and how to test for it reliably.
- SSRF, egress control and scope enforcement in security tooling.
- Authentication and session design: one-time codes, token rotation, mobile token storage.
- Access-control rules for serverless back ends (Firestore and Storage rules).
- Active Directory attack paths and internal penetration-testing methodology.

<details>
<summary><b>Tools I've used in the work above</b></summary>

| Area | Tools |
|---|---|
| Languages | Python · Go · Kotlin · Java · PHP · C++ · TypeScript · Dart · Bash · SQL |
| Offensive security | Burp Suite · Nmap · Impacket · John the Ripper · pwntools · pwndbg · Ghidra |
| Building | FastAPI · Ktor · Jetpack Compose · Flutter · JavaFX · React · Astro |
| Testing | pytest · JUnit · Testcontainers · Firebase Emulator Suite · PHPUnit · Vitest |
| Data | PostgreSQL · MariaDB/MySQL · Cassandra · MongoDB · SQLite · Firebase |
| Delivery | Docker · GitHub Actions · Gitleaks · Semgrep |

</details>

### Research and documentation

**[f4zzie.dev](https://f4zzie.dev)** ([source](https://github.com/f4zzie/MyNotes)) is where the longer write-ups live: Hack The Box and CTF writeups, malware-analysis notes and a phase-by-phase [field manual](https://f4zzie.dev/notes/) for internal penetration tests. Its build refuses to publish CTF flags. Each project above also keeps its own threat model or security notes next to the code.

How I approach each project:

```text
understand the architecture → map trust boundaries → test the assumptions
→ investigate what breaks → fix it → prove the fix with tests → document it
```

### Contact

[f4zzie.dev](https://f4zzie.dev) · [contact@f4zzie.dev](mailto:contact@f4zzie.dev) · [X @f4zzi3](https://x.com/f4zzi3) · [Hack The Box](https://app.hackthebox.com/profile/1381395)

<sub>Everything here was tested on systems I own, training platforms, or targets I was authorised to test.</sub>
