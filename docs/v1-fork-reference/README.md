# v1 Fork Reference

Read-only stash of items from the v1 install at `/home/aswin/nanoclaw-v1` kept around in case they're useful for later debugging. Not loaded by v2 at runtime.

## Contents

- `v1-msteams.ts` — v1's custom Teams channel using `BotFrameworkAdapter`. v2 uses `@chat-adapter/teams` instead (via `/add-teams`). Compare behavior here if v2's Teams formatting/auth ever diverges in surprising ways.
- `BRANCH-FORK-MAINTENANCE.md`, `DEBUG_CHECKLIST.md`, `REQUIREMENTS.md`, `APPLE-CONTAINER-NETWORKING.md` — notes from v1's docs tree.

## Already ported into v2

- The `--network=host` Linux/TrueNAS fix is back in `src/container-runtime.ts`. v1's `hostGatewayArgs()` returned the same.
