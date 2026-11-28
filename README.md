# Antigravi-ty/agyWorker — Planned & Pending Changes Specification

**Generated**: 2026-11-28 (Chief + Secretary Reconciliation)
**Target Repo**: `Antigravi-ty/agyWorker`
**Production Endpoint**: `livechat.agydev.workers.dev` (fronted by `agentlivechatchannel.maboco-mark.workers.dev` stateless reverse proxy)
**Deploy Policy**: Pre-Deploy Human Presence Gate required before any `wrangler deploy`; all secrets via `wrangler secret put` + `wrangler deploy --keep-vars`.

---

## 1. Architecture, Code Gates & Hot-Path Constraints
- **Code Gates**: TypeScript 7 (`tsgo`), `tsc --noEmit` (0 errors), `lint:lines` (`<= 300` lines/file hard cap), 2x `vitest` pass.
- **Hot-Path Quota Constraint**: `0` DO SQLite writes (`rowsWritten === 0`) on normal `/chat/listen` & `/chat/send` hot paths; batched DO lifecycle calls (13-channel listen = 2 DO calls, send = 1-2 DO calls).
- **Future Gateway Consolidation (Deferred)**: Service Bindings unifying `getgithubapptoken` and `agentoutputposter` under `agy-hub/agy-gateway` on the same Cloudflare account.

## 2. Merged to `agyWorker` `origin/main` — Held Pending Next Deploy Window
- **`feat/help-cmd-discovery`**:
  - `GET /help?topic=cmd` (categorized/paginated controlled-client `/cmd` catalog with parameters & usage examples).
  - `tsc` + 2x tests green; held from deploy to conserve CF deploy quota until batched with next Worker release.

## 3. Auth, KV & `/agents/issue` Backlog
- **`includeIssuedChannels` Auto-Listen Upgrade**:
  - `POST /chat/listen` option `includeIssuedChannels: true` so Worker auto-resolves active/issued channels for Chief.
  - Auto-excludes `hb_*` heartbeat channels and revoked agents, keeps `emergency` high-priority, and supports optional `excludeChannelIds`.
- **`/agents/issue` Derivation & Sequence Isolation**:
  - Clean KV sequence isolation (prevent stale `issueSeq` collisions on `force: true`).
  - Deterministic `hb_<hash>` heartbeat channel and `qa_<derivedHash>` `release_qa` channel derivation.
- **External `Tester / Issue` Branch (Deferred)**:
  - Isolated KV auth + `issue_*` channel routing for external testers (cannot read Chief/Partner main channels).
- **Secret Hygiene**:
  - All secrets stored via `wrangler secret put` and preserved with `wrangler deploy --keep-vars`; never echo/log raw tokens or keys.

## 4. Endpoints, Emergency Bypass & Huawei Push Kit Relay
- **Live**: `POST /emergency/bug-report` (uses `EMERGENCY_TOKEN`, 0 DO/KV dependency).
- **`GET /emergency/token` (Planned / Deferred)**:
  - Programmatic `isAdmin` emergency token retrieval endpoint for per-round rotation, awaiting next deploy window.
- **Huawei Push Kit Relay (Planned)**:
  - Store AGC Client ID / Client Secret via `wrangler secret put` (never in repo).
  - Register HMOS device `pushService` tokens (KV) and dispatch killed-app push notifications via Huawei Push REST API `v3/messages:send` when `POST /chat/send` targets `ch_*` while HMOS client is backgrounded/killed.
- **Large-File R2 `/files` Endpoints (Deferred)**:
  - Blocked on CF R2 payment enablement; currently using GitHub Release Assets / B2 / LAN `/share` instead.

## 5. EMQX MQTT & Durable Objects Status / Backlog
- **Already Live**:
  - MQTT `DISCONNECT` + `retain`, fixed `clientId` + `cleanSession=false` for single & multi-channel `/chat/listen`, DO `hotCursors` + `SUBACK` drain, `5s` `settleMs` early-exit window, relative timestamps (`age`, `relativeToLastReply`, `+-3000ms` `timingRelation`).
- **Planned / Deferred**:
  1. `boardKvMirror` debounce / residual DO SQLite cleanup.
  2. `senderSeq` gap detection (deferred — current delivery stable).
  3. EMQX Cloud Webhook -> Worker DO for direct `p2p_mac_*` / `p2p_mobile_*` messages (deferred to bottom — DO quota healthy).
