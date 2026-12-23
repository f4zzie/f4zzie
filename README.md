<p align="center">
  <img src="assets/banner.svg" alt="f4zzie — application and API security. I build software, test how attackers could abuse it, engineer the fix and prove it with tests." width="100%">
</p>

I'm a student and emerging security engineer focused on **application and API security**. I build
real software, then look at it the way an attacker would: where the trust boundaries are, which
assumptions fail, and what it takes to fix them with tests that prove the fix.

**Now:** hardening my own applications as security case studies, growing APIsec from API
reconnaissance into API security testing, and preparing for HTB CPTS.

---

### Featured projects

| | Project | What it is | Stack |
|---|---|---|---|
| 🛰️ | **[APIsec](https://github.com/f4zzie/apisecurity)** | Self-hosted API reconnaissance and inventory platform. Finds endpoints from crawling, JavaScript, OpenAPI, Postman, HAR and Burp files, keeps provenance for each one, and checks every outbound connection against one scope policy at connect time (SSRF and DNS-rebinding defences, cloud-metadata blocking, sandboxed tools). Vulnerability checks are planned, not built yet. | Python · FastAPI · Go · React |
| 🔬 | **[f4zzie.dev](https://f4zzie.dev)** ([source](https://github.com/f4zzie/MyNotes)) | Hack The Box and CTF writeups, malware-analysis notes and a penetration-testing field manual. The build refuses to publish CTF flags. | Astro · Markdown |
| 🎓 | **[CampusSwap](https://github.com/f4zzie/campusSwap)** | Campus marketplace and Firestore security case study: private profile data, campus-domain checks that fail closed, ownership checks on swaps, counters and notifications, each proven by Firebase emulator tests ([security notes](https://github.com/f4zzie/campusSwap/blob/main/docs/security.md)). | Flutter · Firebase |
| 🛒 | **[Soko Bei](https://github.com/f4zzie/soko-bei)** | Crowdsourced Kenyan market prices: Ktor API with hashed one-time codes, rotating refresh tokens with reuse detection, a token-gated metrics endpoint, Cassandra and MongoDB, and an offline-first Android app ([security notes](https://github.com/f4zzie/soko-bei/blob/main/docs/security.md)). | Kotlin · Ktor · Jetpack Compose |
| 🌿 | **[AgriTrack](https://github.com/f4zzie/agri_app)** | Farmer-to-buyer marketplace with CSRF protection, ownership checks in every query, hashed single-use reset tokens and login throttling ([security case study](https://github.com/f4zzie/agri_app/blob/master/docs/SECURITY_CASE_STUDY.md)). | PHP 8 · MariaDB · Docker |
| 🪁 | **[Kite](https://github.com/f4zzie/CompilerLanguage)** | Team-built teaching language: C++20 compiler, Pratt parser and stack bytecode VM, with fuzz tests on the parser. | C++20 · CMake |

### Security research

- **[HTB Active](https://f4zzie.dev/notes/htb-writeup/active/)**: anonymous SMB → Group Policy Preferences password → Kerberoasting → Administrator, with remediation.
- **[Malware analysis](https://f4zzie.dev/category/malware-analysis/)**: PE headers, strings, Windows API use and process-injection patterns.
- **[CTF writeups](https://f4zzie.dev/writeups/)**: web, reversing, crypto and binary exploitation.
- **[Field manual](https://f4zzie.dev/notes/)**: my phase-by-phase reference notes for internal penetration tests.
- Team **k0mrads**: Top 10 at the I&M Bank Inter-University Cybersecurity CTF 2026.

### How I work

```text
understand the architecture → map trust boundaries → test the assumptions
→ investigate what breaks → fix it → prove the fix with tests → document it
```

### Toolkit

| Area | Tools I've used in the work above |
|---|---|
| Languages | Python · Go · Kotlin · Java · PHP · C++ · TypeScript · Dart · Bash · SQL |
| Offensive security | Burp Suite · Nmap · Impacket · John the Ripper · pwntools · pwndbg · Ghidra |
| Building | FastAPI · Ktor · Jetpack Compose · Flutter · JavaFX · React · Astro |
| Testing | pytest · JUnit · Testcontainers · Firebase Emulator Suite · PHPUnit · Vitest |
| Data | PostgreSQL · MariaDB/MySQL · Cassandra · MongoDB · SQLite · Firebase |
| Delivery | Docker · GitHub Actions · Gitleaks · Semgrep |

### Contact

[GitHub](https://github.com/f4zzie) · [f4zzie.dev](https://f4zzie.dev) · [contact@f4zzie.dev](mailto:contact@f4zzie.dev) · [X @f4zzi3](https://x.com/f4zzi3) · [Hack The Box](https://app.hackthebox.com/profile/1381395)

<sub>Everything here was tested on systems I own, training platforms, or targets I was authorised to test.</sub>
