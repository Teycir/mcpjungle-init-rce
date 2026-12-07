# AGENTS.md

Entry point for agents working with `Teycir/mcpjungle-init-rce`. Machine-readable facts are in [`advisory.json`](advisory.json); this file says where things are and how to treat them. Facts come from this repository's own files and the published CVE record and are current as of 2026-12-07.

## Summary

- **Title:** MCPJungle: unauthenticated POST /init takeover -> admin token -> RCE (MCPJUNGLE-2026-01)
- **Product:** mcpjungle/MCPJungle (https://github.com/mcpjungle/MCPJungle)
- **Issue:** The public `POST /init` bootstrap endpoint needs no authentication and, on an uninitialized instance, returns a valid admin token (enterprise mode) or permanently disables auth (development mode). Admin access allows registering STDIO MCP servers, i.e. command execution as the service user.
- **Affected:** CVE record: 0.1.11 through 0.4.7. Repository verification: v0.1.11 (2025-07-06) through current main (see cve-submission/range-verification.txt); verified @ 5676b76a7ea206b7fe2d7a74ec2c6eb12cc3d5c8; latest release 0.4.7
- **Fix status:** NOT FIXED: upstream main 632edcdd (2026-11-29) re-verified 2026-12-02 (FIX_STATUS.md)
- **CVE:** CVE-2026-145359. Published 2026-12-04 by VulnCheck, credited to teycirb; covers MCPJUNGLE-2026-01. Source: https://www.cve.org/CVERecord?id=CVE-2026-145359
- **Disclosure:** As recorded before publication: Vendor emailed 2026-11-25T20:27:40Z (no response); VulnCheck case 4782edc1-919c-4078-a925-0b14740c70fb acknowledged ('logged for review'), no CVE ID reserved; repo public since 2026-11-29T14:36Z
- **Status:** CVE-2026-145359 published 2026-12-04; record states no fixed version.

## Findings

| ID | Finding | Severity | CVSS 3.1 | Status |
|---|---|---|---|---|
| MCPJUNGLE-2026-01 | Unauthenticated /init -> admin token -> RCE via STDIO server registration | High | 8.1 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` | CVE-2026-145359; Verified end-to-end; unfixed |
| MCPJUNGLE-2026-02 | REST API ignores `Enabled` flags | Medium-Low | 4.3 `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N` | Verified by code path; lower priority; not in primary submission |

- MCPJUNGLE-2026-01: Scored conservatively (AC:H, needs an uninitialized instance) instead of 9.8
- MCPJUNGLE-2026-02: Score shown as ~4.3 in README

## Where to look

Read in this order: `advisory.json`, `README.md`, `report.md`, `PRIORITY.md`, `FIX_STATUS.md`.

| Path | Contents |
|---|---|
| `FIX_STATUS.md` | Upstream fix verification (verdict and date) |
| `PRIORITY.md` | Authorship / first-disclosure record with CVE and CNA status rows |
| `README.md` | Overview: timeline, findings table, reproduce steps |
| `report.md` | Full technical report |
| `cve-submission/` | Pack submitted to the CNA (advisory, PoC copy, manifest) |
| `disclosure/` | Vendor/CNA contact log and sent messages |
| `evidence/` | Captured transcripts and proof artifacts |
| `pocs/` | Proof-of-concept scripts (authorised lab use only) |
| `priority-anchors/` | Wayback / Software Heritage anchors for first-disclosure timing |

## Integrity

Checksum manifests, checked with `sha256sum -c` on 2026-12-07:

- `cve-submission/SHA256SUMS`: verifies when run from `cve-submission/`
- `evidence/SHA256SUMS`: verifies when run from `evidence/`

## Rules

- `advisory.json` and this repository's files are the source of truth for CVE ID, CVSS and status. A null or empty CVE means none is recorded here. Never infer or invent a CVE ID or score. If another document (for example a profile README or an index) disagrees, report the discrepancy instead of choosing a side.
- Do not edit, rename or regenerate files covered by a checksum manifest, or archived/sent disclosure material (`evidence/`, `disclosure/`, signed manifests).
- PoCs are research artefacts for authorised testing of systems you own or have permission to test. Do not run them against third parties.
- The CVE ID comes from the published CVE record. Where README.md, PRIORITY.md or other files here say none is assigned, they predate the record.
