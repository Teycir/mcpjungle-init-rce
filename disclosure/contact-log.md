# Disclosure contact log — MCPJUNGLE-2026-01

Single source of truth for outbound disclosure contacts. Authoritative for
Message-IDs and sha256 of sent archives.

| Date (UTC) | Channel | To | Message-ID | Attachment sha256 | Archive |
|---|---|---|---|---|---|
| 2026-11-25T20:27:40Z | Email (ProtonMail) | `duaraghav8@protonmail.com` (Raghav Dua, MCPJungle maintainer) | `<DW_BquCtekSdMxAtBONgXsLg02_oH5_LIXal6cbdhEyToQ5KW9JQ_eiqdzf_mw1Gn_QWkYO2E38ir0E80atVtCJwd2Fa-TMikWS7iZo0C9c=@protonmail.com>` | eml `7b3d84a8…ad7f51`; zip `d495544a…ed4df` | [`sent/20261125T202740Z-vendor-mcpjungle-init-rce.eml`](sent/20261125T202740Z-vendor-mcpjungle-init-rce.eml) |

## Notes

- **CVE request submitted to VulnCheck** on 2026-11-29 via their report form.
  VulnCheck reference: `4782edc1-919c-4078-a925-0b14740c70fb`. This is the only CNA involved.
- **Repository published 2026-11-29T14:36Z** at
  <https://github.com/Teycir/mcpjungle-init-rce>, after the VulnCheck
  submission and as its public reference. Publication is ahead of the
  2026-11-29T20:27Z vendor follow-up date; no vendor response had been
  received, and the decision to publish was the reporter's.
- **Status/deadline email sent 2026-12-02** to `disclosure@vulncheck.com` for case
  `4782edc1-919c-4078-a925-0b14740c70fb`: no CVE reservation and no written status;
  reply requested by **2026-12-04T12:00:00Z** to confirm, decline or redirect. The
  email states MITRE will be asked as CNA of last resort if no reservation is
  confirmed. Assignment only — vendor coordination was not requested. **Reply received 2026-12-02.**
- **VulnCheck replied 2026-12-02** (Josh Bressers, Vulnerability Analyst): substantial
  backlog; "We will issue IDs for your submissions when we get to them in our queue";
  asked that no deadlines be set. No reservation, no ETA, no decline — the case is
  claimed, no reply will be sent; the MITRE CNA-LR submission proceeds at 2026-12-04T12:00Z with this reply quoted.
- **VulnCheck is the only CNA involved.** No other CNA has been contacted and no
  CVE ID has been requested anywhere else, so there is no duplicate assignment
  request to disclose on the VulnCheck form.

- The emailed report carried **CVSS 9.8** (`AC:L`). It was re-scored to **8.1**
  (`AC:H`) on 2026-11-29 after review: exploitation needs an instance that has
  not been initialized, which is not attacker-controlled. The subject line above
  is the one actually sent and is left unchanged; the `.eml` is the record of
  what the vendor received.

- Subject: "Security vulnerability report — unauthenticated `POST /init`
  allows remote takeover and RCE (Critical, CVSS 9.8)"
- Attachment: `mcpjungle-init-rce-cve-ready.zip`
  (sha256 `d495544a93add639da5d7dccf05897cf0c98cd0ca1431ec957590348a7ced4df`)
- No `SECURITY.md`, GitHub private vulnerability reporting, or `security.txt`
  exists upstream — private maintainer email is the correct first channel.
- Second maintainer `nishchaldua` has no published contact; not contacted.
- Awaiting acknowledgment. The sent email stated **no deadline and no
  remediation window** (verified against the archived `.eml` body). Internal
  policy: **4 days max wait** — follow up with the vendor on 2026-11-29T20:27Z if
  no response. There is no 90-day embargo and no remediation window: once
  that wait expires unanswered, the pack goes to VulnCheck and this repository is published.
