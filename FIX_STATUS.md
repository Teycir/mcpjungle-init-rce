# Fix status — verified 2026-12-02T17:58:34Z

**Verdict: NOT FIXED**

- Upstream `main`: `632edcdd23db2825417d4a32f6a4a3b85c448263` (2026-11-29).
- `internal/api/server.go:196` still registers `r.POST("/init", s.registerInitServerHandler())` with no auth middleware or loopback restriction.
- Handler still returns `admin_access_token` for enterprise/production modes (`internal/api/server_config.go`).
- Latest release remains `0.4.7` (2026-10-30); no release ships a fix.

Evidence: `$HOME/BugBounty/fix-status/20261202/175756/evidence/mcpjungle-{server,server_config}-main.{go}`.
