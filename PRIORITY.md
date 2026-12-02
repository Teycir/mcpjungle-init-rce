# Priority record — mcpjungle unauthenticated /init

Citation-ready statement of authorship and first disclosure. Cite this file with the
public repository URL; the CVE assigning body should reference it so credit follows
the research even if the same issue is reported again.

| Field | Value |
|---|---|
| Finding | `POST /init` is registered without authentication and returns an `admin_access_token`; an unauthenticated caller registers a privileged MCP server and reaches command execution |
| Finding ID | MCPJUNGLE-2026-01 |
| Affected | `main` `632edcdd`; latest release 0.4.7 |
| Reporter | Teycir (<https://github.com/Teycir>) |
| Public report | https://github.com/Teycir/mcpjungle-init-rce |
| Vendor notified | 2026-11-25T20:27:40Z — MCPJungle (`duaraghav8@protonmail.com`, Raghav Dua) |
| This repository public | 2026-11-29T14:36Z |
| CVE | none assigned |
| CNA | VulnCheck case `4782edc1-919c-4078-a925-0b14740c70fb`; submission acknowledged ("logged for review"), no CVE ID reserved |
| CNA status request | 2026-12-02 email to `disclosure@vulncheck.com`, reply deadline 2026-12-04T12:00:00Z |
| Advisory source | `report.md` — sha256 `5e95b57edac678fd1769b82d7ca2e2ecbc506ac8d71004d9e72cd0a381ee2be7` |

## Basis for priority

- The vendor notice predates every public artifact and is archived as raw `.eml` with its
  Message-ID in `disclosure/contact-log.md` or `cna/`.
- The advisory and reproduction package were public before any CVE record for this finding
  existed; no CVE ID has been reserved or published.
- The commit history of this repository carries the disclosure timeline, and the advisory
  hash above pins the text a CNA can reference.

## Independent timestamps

- Wayback Machine snapshot 2026-12-02T20:26:05Z: <https://web.archive.org/web/20261202202605/https://github.com/Teycir/mcpjungle-init-rce>
- Software Heritage full visit 2026-12-02T21:00:16Z: `swh:1:snp:c32eb25be9e289c2c2a840b530d2703e54e22f5d` — <https://archive.softwareheritage.org/swh:1:snp:c32eb25be9e289c2c2a840b530d2703e54e22f5d>
- Archived Wayback capture committed under `priority-anchors/` (sha256 pinned in `priority-anchors/VERIFY.md`); its SHA-1 Base32 equals the CDX digest `TE4DRUJPTDEVVY2TCGX3UIY2O6ZVF3KD`.

## Not claimed

- No CVE ID, no GHSA, and no vendor acknowledgement of the finding itself.
- Severity ratings are the reporter's own and are not vendor-confirmed.
