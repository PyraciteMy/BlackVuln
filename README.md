# BLACK-VULN v1.0.0

### Python-Based Red Team Security Assessment Toolkit

**Developed by PyraciteMY**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Version](https://img.shields.io/badge/Version-1.0.0-red)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey)
![Status](https://img.shields.io/badge/Status-Experimental-orange)
![License](https://img.shields.io/badge/License-Not%20Specified-lightgrey)

---

## Overview

**BLACK-VULN** is a Python-based security assessment toolkit developed by **PyraciteMY**.

The project combines web reconnaissance, vulnerability checks, phpMyAdmin security testing, Active Directory assessment and Exploit-DB search functionality into one interactive command-line application.

BLACK-VULN is developed for cybersecurity research, authorized penetration testing and controlled security lab environments.

## Features

### 1. CVE Scanner

Includes a built-in vulnerability database with checks for:

| Identifier | Vulnerability |
|---|---|
| CVE-2014-6271 | Shellshock |
| CVE-2021-41773 | Apache Path Traversal |
| CVE-2026-137330 | vBulletin2Shell |
| CVE-2026-0770 | Langflow RCE |
| CVE-2016-5734 | phpMyAdmin preg_replace RCE |
| CVE-2018-12613 | phpMyAdmin LFI |

The database also includes several phpMyAdmin security testing entries.

CVE identifiers and descriptions should be independently verified before relying on the results.

### 2. Web Reconnaissance

- Subdomain discovery through crt.sh.
- Basic TCP port scanning.
- DNS hostname resolution.
- Identification of selected open ports.

### 3. Web Security Testing

Includes testing routines for:

- Reflected Cross-Site Scripting (XSS).
- Local File Inclusion (LFI).
- Web application vulnerability indicators.

### 4. phpMyAdmin Security Module

The phpMyAdmin module contains testing routines for:

- Authentication configuration bypass.
- Default credential testing.
- Two-factor authentication configuration.
- WebAuthn authentication handling.
- phpMyAdmin vulnerability checks.

### 5. Active Directory Module

Integrates with Impacket utilities for selected Active Directory operations:

- SAMR enumeration.
- Active Directory user enumeration.
- DCSync-related functionality.

The DCSync functionality is highly privileged and can expose domain credential hashes. It must only be considered in an explicitly authorized lab or assessment.

### 6. Exploit-DB Search

- Retrieves the Exploit-DB CSV index.
- Searches by CVE identifier.
- Searches exploit descriptions using keywords.
- Displays matching entries.
- Downloads selected exploit files.

Downloaded exploit files are external code and should be reviewed before use.

### 7. Interactive Post-Exploitation Module

The source includes an interactive post-exploitation interface with functionality associated with:

- Remote command execution.
- System information enumeration.
- Privilege information checks.
- LinPEAS execution.
- Remote file retrieval.
- Reverse shell functionality.

These capabilities can compromise systems and expose sensitive information. They are not suitable for use against systems without explicit authorization.

### 8. Logging

BLACK-VULN creates timestamped log files automatically.

Example:

```text
logs/
└── blackvuln_20261208_120000.txt
```

The exact filename depends on the date and time of execution.

---

## Project Structure

```text
BLACK-VULN/
│
├── BlackVuln(1).py
├── requirements.txt
├── README.md
│
├── logs/
│   └── blackvuln_YYYYMMDD_HHMMSS.txt
│
├── data/
│   └── files_exploits.csv
│
├── exploit/
│   └── downloaded_exploit_files
│
├── targets.txt
├── ad_users.txt
└── ntds_dump*
```

Some directories and output files are generated only when their corresponding modules are used.

## Requirements

- Python 3.x
- pip
- Internet connection for online data retrieval
- Windows or Linux

### Dependencies

The project uses the following packages from `requirements.txt`:

| Package | Minimum version |
|---|---|
| requests | 2.31.0 |
| urllib3 | 2.0.0 |
| impacket | 0.11.0 |

## Installation

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Replace the URL with your actual GitHub repository URL.

### 2. Enter the project directory

```bash
cd BLACK-VULN
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the application

```bash
python "BlackVuln(1).py"
```

If you rename the source file to `BlackVuln.py`, use:

```bash
python BlackVuln.py
```

## Main Menu

The application provides the following interactive menu:

| Option | Function |
|---|---|
| 1 | Auto-Scan All CVEs |
| 2 | Batch Scan |
| 3 | phpMyAdmin Takeover Chain |
| 4 | Web Reconnaissance |
| 5 | Web Attacks (XSS / LFI) |
| 6 | Active Directory Attack |
| 7 | Exploit-DB Search |
| 8 | List All CVEs |
| 9 | Exit |

## Batch Scan

The application supports loading multiple target URLs from a text file.

Example `targets.txt`:

```text
https://lab.example.test
http://192.0.2.10
```

The file path is requested through the batch scan menu.

Only use targets that are explicitly within your authorized testing scope.

## Technical Limitations

BLACK-VULN v1.0.0 is an experimental project. The current implementation has several limitations:

1. TLS certificate verification is disabled in HTTP request handling.
2. The default phpMyAdmin credentials are configured as `root:root`.
3. There is no strict target allowlist or scope enforcement.
4. Some vulnerability checks rely on response markers and may produce false positives or false negatives.
5. Broad exception handling can hide diagnostic information.
6. The phpMyAdmin RCE check references `hashlib` without importing it, which can cause that check to fail.
7. The CVE database requires independent validation.
8. The post-exploitation interface includes functionality that may have serious operational and security consequences.
9. Dependency versions are specified as minimum versions rather than fully pinned versions.

Scan results should not be treated as definitive proof of vulnerability or compromise.

## Security Disclaimer

BLACK-VULN is intended for:

- Authorized penetration testing.
- Cybersecurity education.
- Controlled laboratory environments.
- Defensive security research.
- Approved security assessments.

By using this project, you agree that:

- You will obtain authorization before testing any system.
- You will operate only within the approved scope.
- You will not use the software for unauthorized access, data theft or disruption.
- You are responsible for complying with applicable laws and regulations.

**The developer is not responsible for misuse, unauthorized activities, system damage or data loss resulting from this software.**

## Roadmap

Potential improvements for future versions:

- [ ] Strict target allowlisting and scope validation.
- [ ] TLS certificate verification enabled by default.
- [ ] Improved CVE verification.
- [ ] Safer non-invasive vulnerability checks.
- [ ] Improved error handling.
- [ ] JSON and HTML reporting.
- [ ] Dependency pinning.
- [ ] Automated regression tests.
- [ ] Modular code architecture.
- [ ] Improved audit logging.
- [ ] Safer Active Directory auditing.

## Author

**PyraciteMY**

Project: BLACK-VULN  
Version: v1.0.0  
Language: Python  
Category: Cybersecurity / Security Assessment

---

### BLACK-VULN

**RECONNAISSANCE. SECURITY ANALYSIS. RESPONSIBLE TESTING.**

Developed by **PyraciteMY**.
