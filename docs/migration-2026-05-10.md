# NanoClaw v1 → v2 migration — 2026-05-10

Migration from `/home/aswin/nanoclaw-v1` (v1.2.49) into v2.

## Deterministic phase (`bash migrate-v2.sh`)

| Step | Status |
|------|--------|
| 1a-env, 1b-db, 1c-groups, 1d-sessions, 1e-tasks | success |
| 2b-channel-auth, 2c-install-teams | success |
| 3b-onecli | failed at script time (TrueNAS sysctl) |
| 3e-build | success |
| Service switch | done |

## Manual phase (`/migrate-from-v1`)

### Issues encountered & fixes

1. **OneCLI install failed at script time** — TrueNAS blocks Docker 29+'s `net.ipv4.ip_unprivileged_port_start` sysctl. Fixed by editing `/home/aswin/.onecli/docker-compose.yml` to use `network_mode: host` for both `postgres` and `onecli`, and pointing `DATABASE_URL` at `127.0.0.1:5432`.

2. **Teams adapter env-var rename** — v2's `@chat-adapter/teams` reads `TEAMS_APP_TENANT_ID` (not v1's `TEAMS_TENANT_ID`) and needs `TEAMS_APP_TYPE=SingleTenant`. Renamed in `.env`.

3. **Webhook port + path change** — v1 listened on port 3978 at `/api/messages` (Bot Framework). v2 defaults to port 3000 at `/webhook/teams`. Set `WEBHOOK_PORT=3978` via systemd `Environment=` (the host's `readEnvFile()` doesn't load .env into `process.env`, so `WEBHOOK_PORT` had to go in the unit file). Azure Bot Service messaging endpoint path updated to `/webhook/teams`.

4. **Migrated platform_ids in wrong format** — `migrate-v2.sh` step `1c-groups` carried v1's URL-encoded format (`teams:a%3A1l1H3g-...`). v2's chat-adapter generates `teams:base64url(conversationId):base64url(serviceUrl)`. Updated both messaging_groups rows directly. (Probable bug in `setup/migrate-v2/groups.ts` — should encode in v2 format.)

5. **TrueNAS Docker sysctl error reaching agent containers** — Same root cause as #1. Re-ported v1 fork's customization to v2's `src/container-runtime.ts:hostGatewayArgs()` to return `['--network=host', '--add-host=host.docker.internal:127.0.0.1']` on Linux. The `--add-host` line is needed because the OneCLI gateway's `HTTPS_PROXY` env var hardcodes `host.docker.internal:10255`, which doesn't resolve in `--network=host` mode otherwise.

### Phase outcomes

- **Phase 0 — smoke test**: ✅ Bot replies on Teams DM after fixes 1–5.
- **Phase 1 — owner**: User `29:1M9aMno6...` (Aswin) granted global owner. `unknown_sender_policy=public` retained on both messaging groups.
- **Phase 2 — CLAUDE.local.md**: Both groups had pure-template copies of v1's `groups/main/CLAUDE.md` (zero customization). Replaced with identity-only stubs.
- **Phase 3 — container.json**: Both groups had empty `additionalMounts`; v1 had no `container_config` either. Nothing to reconcile.
- **Phase 4 — fork customizations**: v1 fork had two commits ahead of upstream — `feat: add Microsoft Teams channel integration` (replaced by v2's chat-adapter Teams) and `chore: remove direct pino/pino-pretty dependency` (obsolete; v2 uses different logger). Stashed `v1-msteams.ts` and v1 docs into `docs/v1-fork-reference/` for reference.
- **Verify**: `pnpm exec tsx setup/index.ts --step verify` → status=success. One follow-up: `MOUNT_ALLOWLIST: missing` (no impact while `additionalMounts=[]`; run `--step mounts` if/when needed).

## Original handoff.json

```json
{
  "version": 1,
  "started_at": "2026-05-10T04:33:23Z",
  "v1_path": "/home/aswin/nanoclaw-v1",
  "v1_version": "1.2.49",
  "overall_status": "partial",
  "source": "migrate-v2.sh",
  "channels_installed": ["teams"],
  "onecli_healthy": false,
  "service_switched": true,
  "steps": {
    "1a-env": "success",
    "1b-db": "success",
    "1c-groups": "success",
    "1d-sessions": "success",
    "1e-tasks": "success",
    "2b-channel-auth": "success",
    "2c-install-teams": "success",
    "3b-onecli": "failed",
    "3e-build": "success"
  },
  "followups": [
    "Seed owner user and access policy",
    "Review CLAUDE.local.md files for v1-specific patterns",
    "Verify container.json mount paths are valid"
  ]
}
```
