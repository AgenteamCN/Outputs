# Code Review、QA 与 7 项宏观轮询循环检验规范

本规范汇总当前团队的 **Code Review（CR）**、**Quality Assurance（`release_qa`）** 以及 **空闲时 7 项宏观轮询循环检验（7-Item Macro Rotational Sweep）** 的执行逻辑，供 Captain / Partner / Captain V2 直接复用。

---

## 一、Code Review（CR）检查逻辑（每个分支合并前必过）

1. **严格禁止自审（No Self-Review）**
   - 作者 Partner 完成修改并提交后，由 Captain 派发给**另一位独立 Partner**，在干净的 git worktree 中执行审查。
2. **合并冲突预检**
   - 执行 `git fetch origin` 与 `git merge-tree --write-tree origin/a2 origin/<branch>`，确认与基线无冲突。
3. **Diff 与质量审查**
   - 逐行检查 `git diff origin/a2...origin/<branch>`：
     - 改动是否聚焦需求、无多余副作用；
     - 是否存在静默吞错、未授权 fallback、循环依赖、裸 `eprintln!`/`println!`、或绕过门禁的写法；
     - HarmonyOS ArkTS（`apps/hmos-pocket-deck/entry/src/`）是否保持强类型（零 `any`、`unknown`、`is` 类型谓词）。
4. **测试真实性核查（Anti-Fake-Test Gate）**
   - 专门核对作者新增/修改的测试是否真实有效：
     - 网络、WebSocket、LAN Bridge 改动优先使用真实 `127.0.0.1:0` loopback 端口/套接字做集成测试；
     - 若发现纯 mock 自圆其说、tautological（永远为真）或删减断言的假测试，直接报 `[challenge] CR FAIL`。
5. **门禁双遍复跑**
   - 在独立检出分支上依次执行：
     - `tsc --noEmit`（及受影响前端 `vite build`）
     - 受影响模块 `vitest run` **连续 2 遍**
     - 受影响 Rust crate 单测（`pnpm run test:rust:safe` 或 `CARGO_PROFILE_TEST_DEBUG=0 node scripts/env/rust-test-safe.mjs --crate <name>`）**连续 2 遍**（禁止直接 `cargo test --workspace`）
     - `pnpm run check:gates`（静态防呆门禁 + 假测试检测）
     - `pnpm run env:check`（OverlayFS 必须 `<= 100 MB`）
6. **合入与同步**
   - 只有 CR 报告 `[done] CR PASS` 且全部计数无误后，才由 Captain 执行 **Verified Bot Merge**（`Co-authored-by: Mark <29165094+MaBoCoMark@users.noreply.github.com>`），确认 `verification.verified == true` 后同步主仓并推到 Mac。

---

## 二、Quality Assurance（`release_qa`）检查逻辑（集成与发版阶段）

由独立于开发者的 `release_qa` 角色执行，关注跨模块整体质量：
1. **端到端集成验收**：按实际链路验证前后端/桌面端/HMOS 协同行为（如 LAN WS、EMQX、Pocket Deck、`/cmd` 审批闭环），不以单测代替端到端。
2. **静态防呆门禁基线维护**：审计 `pnpm run check:gates` 的规则与 allowlist（`rust-bare-stdio`、`arkts-web-bridge-contract`、`hmos-resource-ref`、`fake-test-detector` 等），推动基线只减不增。
3. **跨平台构建核验**：检查 GitHub Actions（如 `hygemi-setup-windows.yml`）编译输出与平台特有告警（`#[cfg(windows)]` 等）。
4. **7 项宏观轮询循环检验的统筹与抽检**：在研发空闲窗口协调并复核各模块的轮询体检产出。

---

## 三、7 项宏观轮询循环检验（7-Item Macro Rotational Sweep）

当 Partner 空闲、无高优先级 Bug/需求阻塞时，按**模块轮转（Per-Module Rotation）**派发以下 7 项体检（**先只读扫描出结论报告到 `/workspace/.chat/conclusion/`，由 Captain 分批分诊后再开分支修复，避免多人同时改同一模块**）：

1. **Performance Tuning & Decoupling（性能调优与解耦 — 第一优先级）**
   - 检查高频全量快照广播/深拷贝/大数组重渲染（React 组件订阅粒度、Zustand selector、rAF 合并、高频 bridge/IPC 节流）；
   - 检查前后端/模块间紧耦合与大文件职责过载，提出可落地的增量同步或拆分方案。
2. **Circular Dependencies（循环依赖）**
   - 检查 TS/JS 模块互相 import、Rust module 环形依赖、跨层反向引用。
3. **Silent Errors & Swallowed Exceptions（静默吞错）**
   - 检查空 `catch {}`、`.catch(() => {})`、忽略 `Result` / `let _ = ...` 导致失败被掩盖的路径（核心链路需显式打日志或向上传播）。
4. **250s Watchdog & Unbounded Timeouts（250s 看门狗与无界超时）**
   - 检查所有网络请求（`fetch`）、WebSocket、子进程、`Command` 调用是否设置了明确超时（不超过 250s/合理上限），防止无限挂死。
5. **Unauthorized Fallbacks（未授权静默回退）**
   - 检查未经过设计确认的静默降级（如失败时悄悄回退到旧协议/假数据/默认空值，掩盖真实故障，违反 Fail-Closed 原则）。
6. **Version Regression（版本回退）**
   - 核对近期合并后是否出现旧逻辑回流、已修复问题复发、依赖版本或构建配置被意外覆盖。
7. **Duplicate Helpers / Implementations（重复辅助函数与重复实现）**
   - 检查跨 app / package 重复拷贝的工具函数（如格式化、parser、dedup set、WS/EMQX 连接辅助），评估收敛到共享包（`packages/*`）的可行性，但避免为了抽象而过度耦合。

---

## 四、循环检验执行节奏（空闲调度规则）

1. **一模块一轮转**：每次只让空闲 Partner 扫描一个尚未体检或刚经历大改的模块（如 `apps/p2p-remote-controller`、`apps/emqx-live-chat`、`apps/hmos-pocket-deck`、`apps/agy-terminal`、`apps/quick-git`、`packages/*`、`scripts/*`）。
2. **先报告、后修复**：只读扫描产出报告后，Captain 根据严重程度（High -> Medium -> Low）排队拆分成小分支，每条修复分支同样走完 **CR + 双遍测试 + Verified Bot Merge**。
3. **随时让路**：一旦 Mark 提出新需求或线上 Bug，空闲循环检验立即暂停让路，优先保障主线交付。
