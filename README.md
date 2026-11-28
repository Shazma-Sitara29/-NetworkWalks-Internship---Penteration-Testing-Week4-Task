# Web Application Security Review — Mediroza General Hospital Patient Portal

A black-box Web Application Vulnerability Assessment and Penetration Testing (WAPT) report prepared as part of the **Networkwalks Cybersecurity Internship Program (Week 4, Batch B084)**. The engagement focused on reconnaissance through initial access against the target patient portal under an authorized testing scope.

> **Disclaimer:** This assessment was conducted strictly within an authorized scope with no destructive testing, denial-of-service (DoS), or social engineering performed. Sensitive identifiers and sample patient records have been omitted for privacy and portfolio safety.

---

## Assessment Overview

* **Target:** Mediroza General Hospital Patient Portal (`medirozahospital.com`)
* **Approach:** Black-box assessment (no prior credentials, source code, or internal architecture docs)
* **Engagement Window:** 5-day authorized window
* **Standards & Frameworks:** CVSS v3.1, OWASP Top 10 (A03:2021 – Injection)
* **Scope:** Reconnaissance, threat modeling, vulnerability analysis, exploitation (authentication bypass), and limited post-exploitation session verification

---

## Methodology & Toolchain

| Phase / Tool | Role in Assessment |
| :--- | :--- |
| **Information Gathering** (`whatweb`, `curl`) | Web-server/technology fingerprinting (`PHP/8.2.36`, `LiteSpeed`) and detecting `User-Agent`-based response filtering |
| **Threat Modelling** | Identified authentication endpoints and indexed directories as high-value surfaces for patient data |
| **Vulnerability Analysis & Discovery** (`gobuster`, `curl`) | Content/directory discovery using a browser `User-Agent` to bypass non-browser filtering, plus manual parameter review |
| **Exploitation & Limited Post-Exploitation** (`curl`) | Manual SQL injection testing on the login endpoint, session cookie validation, and checking access to authenticated portal resources

---

## Key Findings & Observations

### 1. Authentication Bypass via SQL Injection (`VULN-001`)
* **Severity:** Critical — **CVSS v3.1:** `9.1` (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`)
* **Mapping:** `CWE-89` | OWASP Top 10 `A03:2021` (Injection)
* **Affected Component:** `/patient/login.php` (`username` POST parameter)
* **Summary:** During reconnaissance, requests using default tool user agents (`WhatWeb`) returned `403` while browser user agents returned `200`, indicating `User-Agent`-based filtering. Using a browser `User-Agent`, injecting SQL syntax into the `username` field bypassed authentication and established an active session (`PHPSESSID`) redirecting to `/patient/portal.php`, exposing patient lab report references.
* **Remediation:** Replace dynamic SQL string concatenation with parameterized queries / prepared statements (e.g., PDO prepared statements in PHP), invalidate/rotate active sessions, and re-test

### 2. Directory Listing / Information Disclosure (`VULN-002`)
* **Severity:** Medium — **CVSS v3.1:** `5.3` (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`)[cite: 6]
* **Mapping:** `CWE-548` (Exposure of Information Through Directory Listing)[cite: 6]
* **Affected Components:** `/patient/`, `/staff/`
* **Summary:** Directory autoindexing exposed filenames, sizes, and modification timestamps (such as application scripts, `reports/`, and `error_log`), aiding attacker reconnaissance.
* **Remediation:** Disable directory indexing at the web server/virtual host level across `/patient/`, `/staff/`, and all application directories, and move operational logs/files outside the public web root.

### 3. Server-Side Access Control on Indexed Paths (`OBS-001` — Informational)
* Direct requests to `/patient/reports/` and `/patient/error_log` returned `HTTP 403 Forbidden`, showing that directory listing alone did not directly expose the contents of those specific paths during verification.

---

## Risk Summary & Remediation Roadmap

| ID / Item | Risk Level | Priority | Key Action | Owner |
| :--- | :--- | :--- | :--- | :--- |
| **VULN-001** | Critical | **P1 (Immediate)** | Parameterize all SQL queries; invalidate & rotate sessions[cite: 4, 7] | Application Dev Team[cite: 7] |
| **VULN-002** | Medium | **P1 (Immediate)** | Disable directory autoindexing on `/patient/` and `/staff/`[cite: 6, 7] | Infrastructure / Hosting[cite: 7] |
| **Hardening** | Medium | **P2 (1–2 Weeks)** | Move `error_log` & sensitive files outside web root; enforce per-user record authorization on report downloads[cite: 5, 7] | Infrastructure / Dev Team[cite: 7] |
| **Verification** | — | **P3 (Next / Post-Fix)** | Conduct source-code review of auth/query logic and re-test all fixes[cite: 7] | Dev & Assessment Teams[cite: 7] |

---

## Repository Contents

* `WAPT.pdf` — Full Week 4 VAPT report, command outputs, and evidence[cite: 1, 8].
