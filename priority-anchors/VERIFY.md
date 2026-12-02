# Anchor verification — mcpjungle-init-rce

- Captured locally (UTC): 2026-12-02T23:29:51Z
- Source: Wayback raw capture `id_` — <https://web.archive.org/web/20261202202605id_/https://github.com/Teycir/mcpjungle-init-rce>
- Archived bytes: `wayback-20261202202605.html` (50220 bytes), sha256 `c786efd40b5ba3c1b866fe8b4b110ec33c2baadc129bac9fe3883f0896235fab`
- CDX row: `wayback-20261202202605.cdx.json`, sha256 `76f09314869ba7c478b6812d033f0700c855efc305dcfa6e11eb533a4123df8f`
- Integrity: SHA-1 of the archived bytes, Base32-encoded, equals the CDX `digest`: `TE4DRUJPTDEVVY2TCGX3UIY2O6ZVF3KD` — **match**
- Capture timestamp was chosen by the Internet Archive (2026-12-02), independent of the reporter.

## Software Heritage

- Full visit 2026-12-02T21:00:16Z — `swh:1:snp:c32eb25be9e289c2c2a840b530d2703e54e22f5d`
- <https://archive.softwareheritage.org/swh:1:snp:c32eb25be9e289c2c2a840b530d2703e54e22f5d>
- Origin save request: <https://archive.softwareheritage.org/api/1/origin/save/2718651/>

## Reproduce

```sh
curl -sSL https://web.archive.org/web/20261202202605id_/https://github.com/Teycir/mcpjungle-init-rce | sha1sum
# expect TE4DRUJPTDEVVY2TCGX3UIY2O6ZVF3KD (Base32 of the SHA-1) and the sha256 above
```
