# Security Policy

Code Knowledge (`ck`) takes the security of our platform, CLI, Model Context Protocol (MCP) servers, and community seriously. This document outlines our security policies, supported versions, and procedures for reporting potential vulnerabilities.

---

## 1. Supported Versions

Security updates and critical patches are provided for the following releases:

| Component | Supported Version | Notes |
| :--- | :--- | :--- |
| **CLI (`ck`)** | Latest minor release (`0.5.x`) | Users are encouraged to stay up-to-date via `ck upgrade` or `npm i -g @kairainy/ck@latest`. |
| **Server / Portal API** | Current production deployment | Actively running at `https://codeknowledge.io.vn`. |
| **MCP Servers** | Latest bundled release | Stdio and HTTP MCP implementations bundled with `ck`. |

---

## 2. Reporting a Vulnerability

If you believe you have found a security vulnerability in Code Knowledge, please report it responsibly through private channels. **Do NOT open public issues, discussions, or pull requests for undisclosed vulnerabilities.**

### Private Reporting Channels

- **Primary Contact**: Send an email to [kairainyomni@gmail.com](mailto:kairainyomni@gmail.com) with the subject prefix `[SECURITY VULNERABILITY]`.
- **Secondary / Mirror**: Submit a Private Security Advisory via GitHub repository security tabs on the mirror:
  [https://github.com/kairainyomni/code-knowledge/security/advisories/new](https://github.com/kairainyomni/code-knowledge/security/advisories/new).

### What to Include

To help us triage and investigate efficiently, please provide:
1. A clear description of the vulnerability and its potential impact.
2. Step-by-step instructions or a minimal Proof of Concept (PoC) to reproduce the behavior.
3. Affected components (e.g., CLI, MCP server, web API routes, authentication).
4. Any proposed mitigation or patch, if available.
5. Your contact details for disclosure coordination.

---

## 3. Response & Resolution Commitments

We strive to meet the following target timelines for responsible disclosure:

- **Initial Acknowledgment**: Within **7 business days** of receiving your report.
- **Triage & Severity Assessment**: Within **14 business days**.
- **Fix & Advisory Release**: Within **90 days** (faster for Critical and High severity issues).

*Note: These timeframes are target objectives. We coordinate with researchers on mutual disclosure timelines before publishing CVEs or public release notes.*

---

## 4. Scope

### In-Scope
- Remote code execution (RCE) or arbitrary command execution outside explicit sandboxes.
- Authentication or authorization bypass across tenants, repositories, or portal ACLs.
- Prompt injection defenses escaping agent fences or performing unauthenticated state mutations.
- Path traversal, arbitrary file writes, SSRF, SQL injection, or graph injection vulnerabilities.
- Supply chain integrity issues in the npm package wrapper, installers (`install.sh`, `install.ps1`), or CI release pipelines.

### Out-of-Scope
- Denial of Service (DoS) or Distributed Denial of Service (DDoS) attacks against live services (`codeknowledge.io.vn`).
- Accessing, modifying, destroying, or exfiltrating data belonging to other tenants.
- Spam, social engineering, or phishing attacks against Code Knowledge developers or operators.
- Physical attacks or issues requiring pre-existing full local root/administrator control on the user's host.
- Theoretical attacks without practical exploitability or measurable impact.

---

## 5. Safe Harbor

We consider good-faith security research conducted under this policy to be authorized. We commit to:
- Not pursuing legal action against security researchers who follow these guidelines.
- Working collaboratively with you to understand, validate, and remediate reported findings.
- Crediting your responsible disclosure in our release notes and advisories (unless you prefer to remain anonymous).

---

## 6. Network & Telemetry Transparency

Code Knowledge values your privacy and sovereignty over your codebase:
- **No Source Code Uploads**: The CLI, local parsers, and local indexing pipelines operate strictly on your machine. Source files, AST nodes, and code diffs are **never** transmitted to external cloud providers without explicit user configuration.
- **Token Telemetry**: Telemetry pushed to the portal contains strictly aggregated token usage counts, model identifiers, and anonymized savings metrics. You may opt out or disable telemetry completely at any time:
  ```bash
  export CK_TELEMETRY=off
  # or
  ck config set telemetry.enabled false
  ```

---

## 7. Binary Integrity Verification

All releases published to GitHub Releases and the Code Knowledge portal provide verifiable cryptographic checksums:

- Each release includes a consolidated `SHA256SUMS` file.
- Verify archive integrity before installation:
  - **Linux / macOS**:
    ```bash
    sha256sum -c --ignore-missing SHA256SUMS
    # or
    shasum -a 256 -c SHA256SUMS
    ```
  - **Windows (PowerShell)**:
    ```powershell
    (Get-FileHash -Path .\ck-x86_64-pc-windows-msvc.zip -Algorithm SHA256).Hash
    ```
  - **Digital Signatures**: Where signed with Cosign, verify release blobs using the official public key:
    ```bash
    cosign verify-blob --key packaging/cosign.pub --signature SHA256SUMS.sig SHA256SUMS
    ```
