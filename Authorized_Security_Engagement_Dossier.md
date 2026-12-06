# Authorized Security Engagement Dossier: Legal Scope, Asset Inventory & Threat Model

| Field | Detail |
|---|---|
| **Prepared By** | Akasha Veeran (Intern, Cybersecurity & Ethical Hacking) |
| **Organization** | RabTech Academy |
| **Student ID** | RAB-2026-AD2FE3E88A |
| **Batch** | BATCH-DEC-2026 |
| **Task** | Task 02: Legal Scope, Asset Inventory & Threat Model |
| **Target Environment** | Local isolated vulnerable lab on Host-Only network `192.168.56.0/24` (mask `255.255.255.0`) |
| **Classification** | Internal, Training Use Only |

## Document Control

| Version | Date | Author | Change Description | Status |
|---|---|---|---|---|
| 0.1 | 2026-12-04 | Akasha Veeran | Initial draft, scope and asset inventory | Draft |
| 0.2 | 2026-12-05 | Akasha Veeran | Added DFD, STRIDE register, RoE | Draft |
| 1.0 | 2026-12-06 | Akasha Veeran | Final for submission | Released |

---

## Section 1: Written Authorization & Scope Definition

### 1.1 Statement of Authorization

I, the undersigned Lab Owner, confirm that I own and control the virtual lab environment described in this dossier. I grant Akasha Veeran (Security Tester, Student ID RAB-2026-AD2FE3E88A) explicit, written permission to perform security testing against the **In-Scope Assets** in Section 1.2, using only the **Authorized Methods** listed, during the windows defined in Section 5.

This authorization:

- Applies solely to the isolated Host-Only network `192.168.56.0/24`.
- Does not extend to any system, network, account, or data outside that network.
- May be revoked by the Lab Owner at any time, taking effect immediately.
- Expires on **2026-12-31 23:59 IST** unless renewed in writing.

The testing is conducted for educational purposes under the RabTech Academy internship programme and is intended to comply with applicable law, including the Information Technology Act, 2000 (India), Section 66 (computer-related offences), and the Academy's code of conduct.

### 1.2 In-Scope Assets

| Asset ID | Hostname | IP Address | Ports / Services | OS / Stack | Authorized Testing Methods |
|---|---|---|---|---|---|
| A-01 | `kali-attacker` | 192.168.56.10 | Tester workstation (SSH 22, local only) | Kali Linux 2026.x | Origin of all testing; tooling host (not a target) |
| A-02 | `juiceshop-web` | 192.168.56.20 | 3000/tcp (HTTP) | OWASP Juice Shop, Node.js, Express, Angular, SQLite | Port/service scanning, web app testing per OWASP WSTG, authenticated and unauthenticated fuzzing (rate-limited), API testing, manual exploitation |
| A-03 | `meta2-legacy` | 192.168.56.30 | 21 FTP, 22 SSH, 23 Telnet, 25 SMTP, 80 HTTP, 139/445 SMB, 3306 MySQL, 5432 PostgreSQL | Metasploitable 2 (Ubuntu 8.04) | Vulnerability scanning, service enumeration, exploitation via Metasploit, credential testing against lab accounts |
| A-04 | `dvwa-web` | 192.168.56.40 | 80/tcp (HTTP), 3306/tcp (MySQL, local) | DVWA, Apache 2.4, PHP 8, MariaDB, Debian | Web app testing at all DVWA security levels, SQLi, XSS, CSRF, file upload, command injection |
| A-05 | `lab-vswitch` | 192.168.56.0/24 | Virtual Host-Only adapter | VirtualBox Host-Only network | Passive packet capture only (Wireshark/tcpdump) |

### 1.3 Out-of-Scope Targets

| Target | Reason |
|---|---|
| Host operating system and hypervisor (including host adapter `192.168.56.1`) | Owned system outside the lab boundary; risk of host compromise |
| Any public IP address or the Internet | No authorization; legal exposure |
| RabTech Academy / university networks, Wi-Fi, and servers | Not owned by the Lab Owner |
| ISP infrastructure and DNS resolvers | Third-party property |
| Cloud services, package mirrors, and update servers | Third-party property |
| Any other VM on the host not listed in Section 1.2 | Not authorized |

### 1.4 Prohibited Actions

1. Denial of Service or Distributed Denial of Service testing of any kind, including SYN floods and resource exhaustion.
2. Ransomware, wiper, worm, or self-propagating malware simulation.
3. Enabling a NAT or Bridged adapter on any lab VM while an exploit session is active.
4. Pivoting from a target VM to the host or any external network.
5. Exfiltration of real personal data or use of real credentials.
6. Social engineering of real people.
7. Testing outside the authorized windows or after a Kill Switch event (Section 5.4).
8. Modifying or deleting the lab snapshots in Section 5.1.

---

## Section 2: Asset Inventory & Attack Surface Analysis

| Asset ID | Asset Name | Trust Boundary Zone | Identities / Roles | Data Classification | Primary Attack Surfaces |
|---|---|---|---|---|---|
| A-02 | Juice Shop Web/API | Web Tier (TB-1 / TB-2) | Anonymous, Authenticated User, Admin | Confidential / PII (simulated user records) | REST API, login and registration, JWT handling, product search (injection), file upload, client-side routes |
| A-02-DB | Juice Shop SQLite DB | Database Tier (TB-3) | Service Account (app process) | Restricted / Credentials (hashed passwords) | SQL injection via app layer, file-system access to DB file |
| A-03 | Metasploitable 2 Host | Application Tier (TB-2) | Anonymous (FTP), Authenticated User, root, Service Account (`postgres`, `mysql`) | Restricted / Credentials | Legacy services (vsftpd 2.3.4, Samba, Telnet, distcc), weak passwords, default configs |
| A-03-DB | Metasploitable MySQL / PostgreSQL | Database Tier (TB-3) | Service Account, DB Admin | Confidential / PII (simulated) | Weak or empty DB passwords, remote DB listener |
| A-04 | DVWA Web App | Web Tier (TB-1 / TB-2) | Anonymous, Authenticated User, Admin | Internal | SQLi, XSS, CSRF, file upload, command injection, brute force login |
| A-04-DB | DVWA MariaDB | Database Tier (TB-3) | Service Account (`dvwa`) | Confidential / PII (simulated) | SQL injection via app layer, default credentials |
| A-01 | Kali Attacker VM | Tester Zone (TB-1 origin) | Security Tester | Internal (tooling, evidence) | Misconfigured listeners, evidence exposure |
| A-06 | Evidence Store | Tester Zone | Security Tester | Restricted (logs, PCAPs) | Unencrypted storage, accidental sharing |

**Data classification key:** Public, Internal, Confidential/PII, Restricted/Credentials. All data in the lab is synthetic or default training data.

---

## Section 3: System Architecture & Data-Flow Diagram

### 3.1 Data-Flow Diagram (Mermaid)

```mermaid
flowchart TD
    TESTER["External Entity: Security Tester (Kali 192.168.56.10)"]
    ANON["External Entity: Anonymous User"]

    subgraph TB1["TB-1: External / Untrusted to Web Tier"]
        WEB1["Process P1: Juice Shop Web (192.168.56.20:3000)"]
        WEB2["Process P2: DVWA Web (192.168.56.40:80)"]
    end

    subgraph TB2["TB-2: Web Tier to Application / API Tier"]
        API1["Process P3: Juice Shop REST API"]
        SVC["Process P4: Metasploitable Services (192.168.56.30)"]
    end

    subgraph TB3["TB-3: Application Tier to Database Tier"]
        DB1[("Data Store D1: Juice Shop SQLite")]
        DB2[("Data Store D2: DVWA MariaDB")]
        DB3[("Data Store D3: Metasploitable MySQL and PostgreSQL")]
    end

    EV[("Data Store D4: Evidence Store")]

    TESTER -->|"F1: HTTP requests"| WEB1
    TESTER -->|"F2: HTTP requests"| WEB2
    TESTER -->|"F3: Scans and exploits"| SVC
    ANON -->|"F4: Browse"| WEB1
    WEB1 -->|"F5: API calls"| API1
    API1 -->|"F6: SQL queries"| DB1
    WEB2 -->|"F7: SQL queries"| DB2
    SVC -->|"F8: SQL queries"| DB3
    TESTER -->|"F9: Logs and PCAPs"| EV
```

### 3.2 Structured Breakdown

**External Entities**

| ID | Entity | Description |
|---|---|---|
| EE-1 | Security Tester | Kali VM at 192.168.56.10 |
| EE-2 | Anonymous User | Unauthenticated HTTP client |

**Processes**

| ID | Process | Location |
|---|---|---|
| P1 | Juice Shop web front end | 192.168.56.20:3000 |
| P2 | DVWA web application | 192.168.56.40:80 |
| P3 | Juice Shop REST API | 192.168.56.20:3000 (`/api`, `/rest`) |
| P4 | Metasploitable network services | 192.168.56.30 (multiple ports) |

**Data Stores**

| ID | Data Store | Classification |
|---|---|---|
| D1 | Juice Shop SQLite DB | Restricted / Credentials |
| D2 | DVWA MariaDB | Confidential / PII (simulated) |
| D3 | Metasploitable MySQL and PostgreSQL | Confidential / PII (simulated) |
| D4 | Evidence Store (encrypted volume on Kali) | Restricted |

**Data Flows**

| Flow | Source | Destination | Protocol / Port | Crosses |
|---|---|---|---|---|
| F1 | EE-1 | P1 | HTTP 3000 | TB-1 |
| F2 | EE-1 | P2 | HTTP 80 | TB-1 |
| F3 | EE-1 | P4 | FTP, SSH, SMB, HTTP | TB-1 |
| F4 | EE-2 | P1 | HTTP 3000 | TB-1 |
| F5 | P1 | P3 | HTTP (in process) | TB-2 |
| F6 | P3 | D1 | SQLite file I/O | TB-3 |
| F7 | P2 | D2 | MySQL 3306 (local) | TB-3 |
| F8 | P4 | D3 | MySQL 3306, PostgreSQL 5432 | TB-3 |
| F9 | EE-1 | D4 | Local file write | Tester Zone |

**Trust Boundaries**

| ID | Boundary | Controls Expected |
|---|---|---|
| TB-1 | External / Untrusted to Web Tier | Host-Only isolation, no NAT, input validation |
| TB-2 | Web Tier to Application / API Tier | Authentication, authorization, session management |
| TB-3 | Application Tier to Database Tier | Parameterized queries, least-privilege DB accounts |

---

## Section 4: STRIDE Threat Model & Abuse Cases

### 4.1 Threat Grouping by STRIDE Category

| Category | Summary of Threats in This Lab |
|---|---|
| **S**poofing | Forged or stolen JWTs, default and weak credentials, session fixation |
| **T**ampering | SQL injection altering data, parameter tampering, malicious file upload |
| **R**epudiation | Missing or weak audit logging, no per-user action tracing |
| **I**nformation Disclosure | SQLi data extraction, verbose errors, exposed FTP/SMB shares, cleartext Telnet |
| **D**enial of Service | Resource-heavy requests, service crashes from unstable exploits (**tested only through observation, never induced**) |
| **E**levation of Privilege | Broken access control, command injection, vulnerable legacy services giving root |

### 4.2 Rating Method

Overall Risk = Likelihood x Impact on a 1 to 5 scale. Critical: 20 to 25 (CVSS 9.0 to 10.0). High: 12 to 19 (CVSS 7.0 to 8.9). Medium: 6 to 11 (CVSS 4.0 to 6.9). Low: 1 to 5 (CVSS 0.1 to 3.9).

### 4.3 STRIDE Threat Register

| Threat ID | STRIDE | Component and Trust Boundary | Abuse Case Scenario | Likelihood | Impact | Risk (CVSS) | Ranked Mitigations |
|---|---|---|---|---|---|---|---|
| T-01 | Spoofing | Juice Shop login, TB-1 | Attacker forges a JWT using the `none` algorithm or a weak secret to act as admin | High | High | **High** (8.1) | 1. Enforce signed algorithms only. 2. Strong rotated secret. 3. Short token expiry |
| T-02 | Spoofing | Metasploitable SSH/Telnet, TB-1 | Brute force of default accounts (`msfadmin`) grants shell | High | High | **High** (8.8) | 1. Disable Telnet. 2. Strong passwords. 3. Key-only SSH and lockout |
| T-03 | Spoofing | DVWA login, TB-1 | Default credentials `admin` with a known password used to log in | High | Medium | **High** (7.5) | 1. Change defaults. 2. Rate limiting. 3. MFA |
| T-04 | Tampering | Juice Shop search/API to SQLite, TB-3 | SQL injection in the search endpoint modifies or reads user data | High | High | **Critical** (9.8) | 1. Parameterized queries. 2. Input validation. 3. Least-privilege DB user |
| T-05 | Tampering | DVWA file upload, TB-2 | Upload of a web shell disguised as an image | Medium | High | **High** (8.8) | 1. Validate type and content. 2. Store outside web root. 3. Disable execution in upload dir |
| T-06 | Tampering | DVWA SQL injection, TB-3 | UNION-based injection alters or dumps `users` table | High | High | **Critical** (9.8) | 1. Prepared statements. 2. WAF rule. 3. DB account separation |
| T-07 | Repudiation | All web apps, TB-1/TB-2 | Actions leave no attributable log, so the tester or an attacker can deny activity | Medium | Medium | **Medium** (5.3) | 1. Central structured logging. 2. Tamper-evident logs. 3. Include user and source IP |
| T-08 | Information Disclosure | Juice Shop API, TB-2 | Broken object-level authorization exposes other users' baskets and profiles | High | Medium | **High** (7.5) | 1. Server-side ownership checks. 2. Non-guessable IDs. 3. Response filtering |
| T-09 | Information Disclosure | Metasploitable SMB/FTP, TB-1 | Anonymous FTP and open SMB shares leak files and credentials | High | High | **High** (8.6) | 1. Disable anonymous access. 2. Restrict shares. 3. Upgrade services |
| T-10 | Information Disclosure | Metasploitable Telnet, TB-1 | Cleartext credentials captured through passive sniffing on the Host-Only network | Medium | High | **High** (7.4) | 1. Replace with SSH. 2. Network segmentation. 3. Encrypted channels |
| T-11 | Denial of Service | Metasploitable services, TB-1 | Unstable exploit crashes a daemon and takes the VM offline (accidental) | Medium | Medium | **Medium** (5.9) | 1. Snapshot before testing. 2. Use safe checks first. 3. Kill Switch on instability |
| T-12 | Denial of Service | Juice Shop API, TB-2 | Unthrottled automated requests degrade the app (**not tested, rate limits enforced**) | Low | Medium | **Low** (4.3) | 1. Rate limiting. 2. Request size caps. 3. Resource quotas |
| T-13 | Elevation of Privilege | Metasploitable vsftpd 2.3.4, TB-1 to TB-2 | Backdoor trigger yields a root shell | High | Critical | **Critical** (10.0) | 1. Remove or patch the service. 2. Firewall the port. 3. Run as non-root |
| T-14 | Elevation of Privilege | DVWA command injection, TB-2 | Unsanitized parameter passes shell metacharacters, giving OS command execution as `www-data` | High | High | **Critical** (9.8) | 1. Avoid shell calls. 2. Allow-list inputs. 3. Run with minimal privilege |
| T-15 | Elevation of Privilege | Juice Shop admin routes, TB-2 | Forced browsing to admin pages reaches admin functions as a normal user | High | High | **High** (8.8) | 1. Role-based access control. 2. Deny by default. 3. Server-side checks |

---

## Section 5: Rules of Engagement (RoE)

### 5.1 Testing Windows & Schedule

| Item | Specification |
|---|---|
| Authorized hours | Mon to Sat, 10:00 to 18:00 IST |
| Blackout periods | Sundays, public holidays, 18:00 to 10:00 IST, and any time the Lab Owner is unreachable |
| Network state | Host-Only adapter only. NAT and Bridged adapters disabled on all lab VMs |
| Baseline snapshot | `SNAP-BASELINE-2026-12-06` taken for A-02, A-03, A-04 before the first test |
| Reset procedure | Revert each target to baseline after every session and after any Kill Switch event. Verify with a port scan that only expected services are listening |
| Snapshot integrity | Record snapshot names and timestamps in the evidence log |

### 5.2 Evidence Handling & Chain of Custody

| Control | Requirement |
|---|---|
| Storage | Encrypted volume (LUKS or VeraCrypt, AES-256) on the Kali VM, mounted only during sessions |
| Hashing | SHA-256 for every log, screenshot, and PCAP at capture time, recorded in `evidence_manifest.csv` (file, timestamp UTC, SHA-256, collector) |
| Verification | Re-hash before submission. Any mismatch is reported as a custody exception |
| Redaction | Mask passwords, tokens, and any personal data in submitted reports. Keep originals in the encrypted store only |
| Transfer | Only the Lab Owner and Academy reviewers, through the Academy portal or an encrypted archive. Never through public sharing links |
| Retention | Keep for 90 days after programme completion |
| Destruction | Securely delete the volume (cryptographic erase, then delete) and record the date |

**Custody log template**

| Evidence ID | Description | Collected By | Date/Time (UTC) | SHA-256 | Location | Transferred To |
|---|---|---|---|---|---|---|
| EV-001 | Nmap scan output, A-02 | A. Veeran | _to be recorded_ | _to be recorded_ | Encrypted volume | N/A |

### 5.3 Communication & Escalation Matrix

| Role | Name | Channel | Responsibility |
|---|---|---|---|
| Security Tester | Akasha Veeran | Academy email and internship chat | Execute testing, log evidence, raise issues |
| Engagement Lead / Lab Owner | _Name to be assigned_ | Academy email, phone | Approve scope, receive escalations, authorize resumption |
| Academy Programme Coordinator | _Name to be assigned_ | Academy email | Policy and compliance questions |

| Severity | Example | Notify | Response SLA |
|---|---|---|---|
| Critical | Kill Switch trigger, traffic outside `192.168.56.0/24`, real third-party data found | Lab Owner immediately (phone then email) | Halt at once. Acknowledge within 15 minutes |
| High | Host instability, unexpected persistence on a VM | Lab Owner by email | 1 hour |
| Medium | Target crash, snapshot restore needed | Lab Owner by email | 4 hours |
| Low | Documentation question, tool issue | Internship chat | 1 business day |

### 5.4 Emergency Stop Conditions ("Kill Switch")

Testing must **halt immediately** when any of these occurs:

| # | Trigger | Technical Indicator | Immediate Action |
|---|---|---|---|
| K-1 | Network bleed outside the lab | Any packet from 192.168.56.0/24 seen with a destination outside it, or a lab VM obtains a default route or a non-lab IP | Disable the Host-Only adapter on all VMs, pause the VMs, notify the Lab Owner |
| K-2 | System instability | Host CPU or memory above 90% for 5 minutes, hypervisor errors, host freeze | Pause or power off target VMs, revert to baseline |
| K-3 | Real third-party data | Any real personal data, credentials, or organization data not created for the lab | Stop, do not copy or view further, secure and report |
| K-4 | Scope violation | Tool targets an address not in Section 1.2 | Terminate the tool, review logs, report |
| K-5 | Unexpected access to the host or hypervisor | Shell or session from a target on the host OS | Stop, disconnect all adapters, report |
| K-6 | Lab Owner revokes authorization | Written or verbal stop request | Stop within 1 minute |

**Resumption:** Testing resumes only after root cause is documented, the lab is reverted to baseline, and the Lab Owner approves in writing.

**Pre-session network check (run before each session):**

```bash
ip -br addr show
ip route
sudo tcpdump -ni eth0 'not net 192.168.56.0/24' -c 20
```

Expected: only a `192.168.56.0/24` address and route, and no captured packets outside that subnet.

---

## Appendix: Sign-Off & Attestation

### Attestation

By signing below, the parties confirm that they have read and agree to the scope, prohibited actions, and Rules of Engagement in this dossier. The Security Tester confirms that all testing will be limited to the assets in Section 1.2 and that the Kill Switch conditions will be obeyed. The Lab Owner confirms ownership of the lab and grants the authorization in Section 1.1.

| | Engagement Lead / Lab Owner | Security Tester |
|---|---|---|
| **Name** | ______________________________ | Akasha Veeran |
| **Title** | Lab Owner / Engagement Lead | Intern, Cybersecurity & Ethical Hacking |
| **Student ID** | N/A | RAB-2026-AD2FE3E88A |
| **Signature** | ______________________________ | ______________________________ |
| **Date** | ____ / ____ / 2026 | ____ / ____ / 2026 |

*End of document.*
