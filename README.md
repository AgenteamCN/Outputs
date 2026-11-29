# Master Backlog & Codebase Audit Report (`origin/a2` @ `943a1b6b` + `agyWorker`)

Consolidated from 4 parallel **strictly read-only** audits (`atlas-102` Parts A & D; `victor_042c18a4` Parts B & C) on `2026-11-29`. No code was modified during this audit; this document serves as the complete handoff specification for **Captain V2**.

---

## Executive Summary

| Area | Status | Key Actionable Items for Captain V2 |
|---|---|---|
| `emqx-live-chat` LAN Auto-Connect | **PARTIAL** | `DEFAULT_LAN_DIRECT_CONFIG.lanEnabled` defaults to `false` (`storage.ts:463`), causing startup & `probeLanRecovery` to skip LAN WS whenever `brokerUrl` is set. |
| `p2p-remote-controller` UI Consolidation | **PARTIAL** | 13 PocketDeck/LAN/desktop components exist only in `p2p-remote-controller` and are not yet ported to `emqx-live-chat`. |
| Multi-Captain `agentBoard` Isolation | **PARTIAL** | Single global `AGENT_BOARD_STORAGE_KEY` in `p2p-remote-controller` & `emqx-live-chat` overwrites across Captains on any `parsed.agentBoard` message. |
| `senderSeq` Gap Detection | **NOT DONE** | 0 matches in `agyDevKit` & `agyWorker`; needs monotonic per-`(channelId, sender)` `senderSeq` + client gap catch-up. |
| EMQX Webhook / Dual-Send to DO | **NOT DONE** | 0 matches in `agyDevKit` & `agyWorker`; needs `POST /emqx/webhook` + EMQX rule engine. |
| `agyWorker` Polish (`includeIssuedChannels`, `Tester/Issue`, `GET /emergency/token`) | **PARTIAL** | `GET /emergency/token` & `boardKvMirror` are in code (pending deploy/secrets); `includeIssuedChannels` & `Tester/Issue` workflow are NOT DONE. |
| HMOS Voice Hotwords + Cloud Sync | **PARTIAL** | Lexicon UI/bridge done; `HMOS_SPEECH_DEFAULT_SETTINGS.hotwords` is `[]` (`hmosSpeechSettings.ts:54`) and no cloud sync. |
| HMOS PenKit / Battery Wattage / Multi-Window / PasteButton | **NOT DONE / PARTIAL** | `batteryInfo.voltage`/`nowCurrent` missing; `PocketDeckView.tsx:144,305,494` uses `localStorage` for channel/draft; `launchType`, `PenKit`, `PasteButton` not added. |
| HMOS Push Kit (`@kit.PushKit`) | **PARTIAL** | `PushServiceHelper.ets` + `PushPreflight.ts` done; blocked on Mark's AGC `client_id` + Service Account Key JSON (`PS256` JWT in `agyWorker`). |
| Linux HMOS R2 Links & TS-AST ArkTS Gate | **PARTIAL** | `--with-hmos` hooks exist (`bootstrap.sh:280-324`), no default R2 URLs; `hard-gates.mjs` has regex gate only, no `ts.createSourceFile` AST gate. |
| `apps/quick-git` Rename (`branch-lens` / `branch-deck`) | **NOT DONE** | 44 files across 6 areas impacted; `/cmd` `restore` skips untracked files & `diff` hardcodes `targetRef: null`. |
| `apps/agy-task-manager` (P2 SSE, `.oneshot.partial`, token delta, step stop) | **DONE** | All 4 verified implemented & tested in `origin/a2`. |
| `apps/agy-terminal` (Runner & High-Risk `/cmd`) | **DONE / BY DESIGN** | Thin Rust runner (`707` lines), `safe_eprintln!`, bounded timeouts; shell `/cmd` intentionally blocked. |
| `apps/hygemi-setup` (`GRANT_ALREADY_INSTALLED`) | **DONE** | Idempotent same-machine retry verified (`hygemi_setup.rs:790-798`); minor unused `mut` warning at `orchestrator.rs:377`. |
| `scripts/` (`devWatch cargo-sweep`, `check:gates` allowlist) | **DONE / PARTIAL** | `cargo-sweep` done; 11 baseline allowlist items remain (`PinningUtils.ts:69-72`, `hygemi-setup/src/*.rs`). |

---

## Part A: `apps/emqx-live-chat`, `apps/p2p-remote-controller`, `packages/emqx-chat-core`

### A1. `emqx-live-chat` Startup Auto-Connect to LAN WS — **PARTIAL**
- **Root Cause of "emqx live chat不会主动连接局域网" on `943a1b6b`**:
  1. `apps/emqx-live-chat/src/utils/storage.ts:463`: `DEFAULT_LAN_DIRECT_CONFIG.lanEnabled` defaults to `false`.
  2. `apps/emqx-live-chat/src/hooks/useEmqxLiveChat.ts:1304-1308`: When `cfg.brokerUrl.trim()` is configured, mount `useEffect` calls `connect()`.
  3. `apps/emqx-live-chat/src/hooks/useEmqxLiveChat.ts:683,795-835`: `connect()` checks `const lanReady = lanCfg.lanEnabled;` — because `lanEnabled` is `false`, `connect()` skips probing LAN WS and connects straight to EMQX.
  4. `apps/emqx-live-chat/src/hooks/useEmqxLiveChat.ts:1205,1216`: `probeLanRecovery` also gates on `lanConfig.lanEnabled`.
  5. `apps/emqx-live-chat/src/services/lanDirectClient.ts:173-203`: `getDefaultLocalLanWsCandidates()` only adds `window.location.hostname` if `isPrivateLanOrMdnsHost(hostname)` is true, otherwise only `127.0.0.1:14210`.
- **Spec**: Default `DEFAULT_LAN_DIRECT_CONFIG.lanEnabled` to `true` (or probe local LAN candidates whenever `lanEnabled !== false` even when `brokerUrl` is set, with 800-1500ms timeout and EMQX fallback).

### A2. `p2p-remote-controller` UI Consolidation into `emqx-live-chat` — **PARTIAL**
- **Already in `emqx-live-chat`**: `ChannelListPanel`, `AgentBoardPanel`, `ChatStreamPanel`, `TodoSyncPanel`, `DiagSourcesPanel`, `ConnectionSettingsPanel`.
- **Missing from `emqx-live-chat` (only in `apps/p2p-remote-controller/src/components/`)**:
  1. PocketDeck tabs: `PocketDeckLlmControlTab.tsx`, `PocketDeckOutputsTab.tsx` + `InlineDiffView.tsx`, `PocketDeckDirectTab.tsx`, `PocketDeckBridgeTab.tsx` + `ManagedWindowSidebar.tsx` + `SafariControlStrip.tsx`.
  2. LAN utilities: `LanClipboardBar.tsx`, `LanSharingModal.tsx`.
  3. Desktop/ecosystem cards: `HygemiSetupCard.tsx`, `CellularP2pSettingsCard.tsx`, `QuickGitGraphView.tsx`, `QuotaAlertsBanner.tsx`, `DebugConsoleTabs.tsx`, `BatchDispatchApprovalPreview.tsx`.

### A3. Monolith & Rotational Sweep Highlights
- **Monoliths to decompose**: `PocketDeckView.tsx` (2,836 lines), `lan_server.rs` (2,625 lines), `useEmqxLiveChat.ts` (1,702 lines), `emqxCommandRouter.ts` (1,324 lines).
- **Subprocess timeouts**: `lan_server.rs:116` (`git rev-parse`) and OS URL openers (`lan_server.rs:1884-1898`, `hygemi_setup.rs:1465-1489`, `commands.rs:2103-2114`) use raw `std::process::Command::new` without `run_command_with_timeout`.
- **Sticky params**: `open_safari_windows` / `open_new_window` verified one-shot (`emqxCommandRouter.ts:391-425`, `emqxCommandRouter.test.ts:1555`).

---

## Part B: `apps/agy-task-manager`, `apps/agy-terminal`, `apps/quick-git`, `scripts/`

### B1. `apps/agy-task-manager` — **DONE**
- **P2 SSE pause/resume & `Last-Event-ID`**: `stream_runner.rs:24-165,989-1017`, `task_commands.rs`, `taskIpcClient.ts:111-126`, `TaskOutputViewer.tsx:578-595`.
- **`.oneshot.partial`**: `paths.rs:125-128`, `task_registry.rs:1059-1091`, `task_commands.rs:697-745,910-1010`, `TaskOutputViewer.tsx:476-492`.
- **Token delta**: `stream_runner.rs:744-750` (`compute_step_usage_delta`) + `delta_text` IPC streaming.
- **Step stop**: `stream_runner.rs:707-790` + `taskPersistence.ts:528`.

### B2. `apps/agy-terminal` — **DONE / BLOCKED BY DESIGN**
- Thin 707-line Rust headless runner (`apps/agy-terminal/src-tauri/src/main.rs`) delegating to `packages/runner-core` (loopback `47821`). Uses `safe_eprintln!` and `run_command_with_timeout` (`2s`/`3s`/`20s`).
- High-risk shell `/cmd` (`run_terminal_command`, `shell_exec`, `exec_shell`, `terminal_command`) intentionally disabled (`emqxCommandRouter.ts:1039-1045`).

### B3. `apps/quick-git` — **NOT DONE (rename)** / **DONE (`/cmd` guards)**
- **Rename impact (`quick-git` -> `branch-lens` / `branch-deck`)**: **44 files** across `apps/quick-git/` (14+ files + dir), `apps/p2p-remote-controller/` (19 files), `apps/unified-tray/` (7 files), `apps/hygemi-windows/src/services/macProxyApprovalCoordinator.test.ts:142`, `packages/emqx-chat-core/src/commandRegistry.ts`, `scripts/env/rust-test-safe.test.mjs`, `pnpm-lock.yaml`.
- **Remaining `/cmd` edge cases (`commands.rs:1369-1510`, `emqxCommandRouter.ts:740-775`)**: `restore`/`discard` use `git checkout -- <paths>` (cannot discard untracked files); `diff` hardcodes `targetRef: null` (no ref-to-ref diff via `/cmd`); `checkout` aborts on dirty tree; `pull_ff` aborts on detached `HEAD`.

### B4. `scripts/` — **DONE (`cargo-sweep`)** / **PARTIAL (11 allowlist items)**
- `devWatch.ts:69-203,411-502` implements `cargo-sweep`.
- `scripts/env/hard-gates-allowlist.json` (11 matched items): `PinningUtils.ts:69-72` (`--safe-area-inset-*`) + `apps/hygemi-setup/src/{emqx_client.rs:260,300,351; logger.rs:115; main.rs:26,29,32,41,47; p2p_transport.rs:82,209; toolchain_downloader.rs:336}`.

---

## Part C: Control-Plane, Chat, `/cmd`, DO Backup, `agyWorker`

### C1. Deferred `agyWorker` Items (`workers/agentlivechatchannel/`)
- `feat/help-cmd-discovery`: **DONE / SUPERSEDED** by `origin/main` (`src/routes/help.ts`, `helpSchemas.ts`).
- `GET /emergency/token`: **DONE in code** (`src/routes/emergency.ts:264-275`, pending deploy/secret).
- `boardKvMirror`: **DONE in code** (`src/do/boardKvMirror.ts`).
- `Tester/Issue`: **PARTIAL** (`"tester"` role accepted in `agents.ts`, no dedicated `/issue` route).
- `includeIssuedChannels`: **NOT DONE** — add optional `includeIssuedChannels?: boolean` to `GET /agents` (`routes/agents.ts` + `storage/d1KvAgents.ts`).
- `HMOS Push Kit` relay: **NOT DONE** — add `POST /push/register` + `POST /push/send` (`PS256` JWT to Huawei Push Kit v3).

### C2. Multi-Captain `agentBoard` Isolation — **PARTIAL**
- **Collision**: Single global `AGENT_BOARD_STORAGE_KEY` in `p2p-remote-controller` (`agentBoard.ts:23-39`, `useEmqxConnection.ts:601-603`, `usePocketDirectChat.ts:617-620`) and `emqx-live-chat` (`useEmqxLiveChat.ts:1054-1056`, `storage.ts:277-297`) overwrites on any `parsed.agentBoard`.
- **Spec**: Key `AgentBoardSnapshot` by `captainId`/`channel` (`Record<string, AgentBoardSnapshot>`) and filter `board.agents` by active channel's owning Captain.

### C3. Backup, EMQX Webhook, `senderSeq`, `/cmd` Discovery
- `POST /channel/backup` + R2 backup: **DONE**.
- `/cmd` discovery (`commandRegistry.ts` + `emqxCommandHelp.ts`): **DONE**.
- **EMQX Webhook (`POST /emqx/webhook`)**: **NOT DONE** (0 matches).
- **`senderSeq` gap detection**: **NOT DONE** (0 matches).

---

## Part D: `apps/hmos-pocket-deck`, `apps/hygemi-setup`, HMOS Tooling/Gates

### D1. HMOS Voice Hotwords + Cloud Sync — **PARTIAL**
- UI/bridge done (`hmosSpeechSettings.ts:143-167`, `HmosTelemetryAndSpeech.ets:153,204-205,383-384`).
- **Missing**: `HMOS_SPEECH_DEFAULT_SETTINGS.hotwords` is `[]` (`hmosSpeechSettings.ts:54`), and no cloud sync.

### D2. Linux `command-line-tools` (`hvigorw`) R2 + TS-AST ArkTS Gate — **PARTIAL**
- `--with-hmos` tmpfs layout done (`bootstrap.sh:280-324`, `doctor.mjs:39,194`), but no default R2 URLs at `bootstrap.sh:301`.
- `hard-gates.mjs:401-412,646` has regex gate only; no `ts.createSourceFile` AST visitor for `apps/hmos-pocket-deck/entry/src/main/ets/**/*.ets`.

### D3. Native `PasteButton` — **NOT DONE**
- 0 matches; add `@kit.ArkUI` `PasteButton` + `pasteboard.getSystemData()` in `apps/hmos-pocket-deck/entry/src/main/ets/pages/Index.ets`.

### D4. Exact Integration Points (`apps/hmos-pocket-deck` & `PocketDeckView.tsx`)
- **PenKit (`@kit.Penkit`)**: **NOT DONE** — `Index.ets` (`HandwriteComponent` / `SourceTool.PEN`), `build-profile.json5` is `5.0.3(15)` (>= API 12).
- **`@ohos.batteryInfo` wattage**: **PARTIAL** — `HmosTelemetryAndSpeech.ets:583-587` & `HmosBridge.ets:174-176` omit `voltage` (uV) & `nowCurrent` (mA, API 12+).
- **Multi-window & storage isolation**: **NOT DONE** — `PocketDeckView.tsx:144,305,494` uses `localStorage` for `agy_pocket_chat_draft_v1` & `agy_pocket_selected_channel_v1` (move to `sessionStorage`); `module.json5:17-41` lacks `launchType` (`multiton`/`specified`) and `EntryAbility.ets` lacks `setMissionLabel`.
- **Push Kit (`@kit.PushKit`)**: **PARTIAL** — `PushServiceHelper.ets:20-58` + `PushPreflight.ts` done; missing `module.json5` `client_id` (blocked on AGC), `notificationManager.requestEnableNotification` + `pushService.on('tokenUpdate', ...)` in `EntryAbility.ets`, and `agyWorker` PS256 JWT relay.

### D5. `apps/hygemi-setup` — **DONE (1 minor gap)**
- `GRANT_ALREADY_INSTALLED` idempotency verified (`hygemi_setup.rs:790-798`).
- Minor gaps: `apps/hygemi-setup/src/orchestrator.rs:377` unused `mut` warning on Linux `--lib`; `rust-test-safe.mjs` omits standalone `apps/hygemi-setup/Cargo.toml`.
