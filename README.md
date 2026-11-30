<div align="center">

[English](#english) &nbsp;·&nbsp; [中文版](#chinese)

</div>

<a name="english"></a>

# Hi, I'm Xianyu Sheng 👋

M.S. in Computer Science @ CQUPT (2027). I build **Agent Harnesses** — the runtime layer that decides whether an AI agent's output can be trusted. I verify my work with reproducible benchmarks, adversarial boundary probing, and upstream contributions, not adjectives.

My design philosophy, shared across everything I build:

> **Let the model think. Let the program decide.**
> LLM output is a *claim*; only a tool result is *evidence*.

The corollary I keep returning to: capability benchmarks measure the model, but **the harness is what makes a result trustworthy**. So I work on the layers between "the model said something" and "the system can act on it" — constraint boundaries, evidence gates, and evaluation you can reproduce.

---

## Featured work

### [Xenon](https://github.com/xianyu-sheng/Xenon) — Agent Harness

An open-source runtime for running, constraining, and evaluating AI coding agents. The core contribution is **architectural**: treating constraint and verification as first-class layers that sit *between* reasoning and tool execution, rather than as afterthoughts.

**Why it matters:** Most agent projects prove capability with benchmarks, then ship a different system to users. Xenon goes one step further and makes the *claim of completion* itself an architectural object: a single loop whose only committer is the finalizer, whose claims must bind to receipts, and whose ledger replays byte-for-byte. Everything below was measured on the project's own harness, with protocol and per-run artifacts published.

**Key results:**
- **v1.1 (2026-11-16)**: the evidence becomes something you *look at*. `xenon --dashboard` serves the **same kernel session** to a token-gated, loopback-only panel set — overview, diff, execution, evidence chain in a four-panel grid (tabs below 1400px); type in either side, approve in either. The release also closes two verification gaps found by running real tasks through the shipped front-end: a turn that names files to read can no longer be reclassified as chat and answered from memory (it runs as a read-only tool turn, and when it did not run what it was asked to run the evidence chip says `partial`, not `verified`), and "先不要改任何文件" no longer opens `file_changed` debt for the file the user asked you not to touch. Nine real-task scenarios through the shipped entry point: **54/54** assertions, wall clock and billed tokens recorded.
- **v1.0 (2026-11-12)**: the harness now owns *every* turn. The seven isomorphic "engines" are one `LoopRuntime` + phase profiles (`direct` / `plan-execute`; `react` is an alias of `direct`); plain conversation is recorded in the same append-only ledger as tool work. Crash recovery is per call — a `tool_started` without a receipt becomes `outcome=unknown` plus debt and is **never replayed automatically**. Credentials are encrypted at rest (Windows DPAPI, keyring optional), configuration layers user → project → env → CLI, sandbox backends (process / Docker / WSL) are a fail-closed seam, and the TypeScript (Ink) UI ships prebuilt inside the wheel. Xenon also **runs as an MCP server** (`xenon mcp-serve`: run task / read evidence / audit a transcript), verified end-to-end against Claude Code 2.1.319 with the raw handshake published.
- **SWE-bench_Lite** (deepseek-v4-flash, 120 steps, official harness, blind — no test patch, no test-name hints): three runs average **62.2%** on a frozen 30-instance sample (seed 20260729) and **52.2%** on a zero-overlap held-out sample (seed 20261016). The previous generation (v0.8.5) scores 63.3% and 46.7% on the same two samples — the sign flip between samples showed the original sample carried in-sample tuning, so the held-out number is the one to trust. **Scope:** these runs date from 2026-10-16; the 1.0 kernel has *not* been re-benchmarked yet, and I would rather say so than imply a current score. (Superseded: the v0.8.2 "40.0% instance-level" was a five-engine union; and v0.8.3+ runs before 2026-10 injected test names into the prompt.) Methodology, manifests, per-run results and sha256-checked archives: [EVAL_RESULTS.md](https://github.com/xianyu-sheng/Xenon/blob/main/docs/EVAL_RESULTS.md).
- **Security hardening (v0.8.5)**: Found and fixed two real sandbox escapes via systematic boundary probing — path fence symlink bypass + runtime binding gap. Each came with POC, validity self-check (revert → must fail), and regression tests, validated end-to-end.
- **Kernel architecture**: one `LoopRuntime`, one append-only ledger, one set of read-only projections. Capability catalog (read/search/discover/edit/verify/vcs/shell/remote), typed receipts, V0/V1/V2 verification, claim→fact binding, V2 coverage audit, one-shot approvals, MCP per-tool ToolSpecs **in both directions** (client and server), and a finalizer that owns delivery commits with preflight audit/rollback.
- **Engineering**: 4,231 tests passing (100 skipped) across Python 3.10–3.12, a kernel-purity guard, a docs-reference guard, and a vocabulary guard that scans string literals (including multi-line docstrings) so retired design language cannot come back; patch coverage gated at 100% on every change; hash-chain tail checks, real TTY approval/plan transcripts, a real-ConPTY two-turn self-evolution check, and reproducible delivery-failure/rollback tests.

<p align="center">
  <img src="https://raw.githubusercontent.com/xianyu-sheng/Xenon/v1.1.1/docs/evidence/component-matrix/img/dashboard-grid.png" alt="Xenon dashboard after two real turns: the read-only turn is marked partial, the diff shows the verified calc.py patch, the execution panel shows the hash chain, the evidence chain is complete" width="820">
</p>
<p align="center"><sub>Two real turns through the shipped TypeScript front-end under ConPTY, screenshotted from the live page — not a mockup. Turn 1 (read-only, no test run) is evidence <code>partial</code>; turn 2 (patch + approved pytest) is <code>verified</code> with its delivery commit.</sub></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/xianyu-sheng/Xenon/v1.1.1/docs/evidence/component-matrix/img/dashboard-tabs.png" alt="The same session below 1400px: the panels collapse into tabs, and the overview shows per-model tokens, latency, cost and cache-hit rate" width="820">
</p>
<p align="center"><sub>The same session below 1400px — tab layout, with per-model tokens, cost and cache-hit rate from the turn that just ran.</sub></p>

**Recognition:** featured in [Awesome-MCP-ZH](https://github.com/yzfly/Awesome-MCP-ZH) (MCP clients → verifiable terminal coding agent), [awesome-opensource-ai](https://github.com/alvinreal/awesome-opensource-ai) (Agentic AI & Multi-Agent Systems → Autonomous Coding Agents), [awesome-mcp-lists](https://github.com/collabnix/awesome-mcp-lists) (Collabnix; MCP Clients → Command Line Tools), and [awesome-ai-coding-tools](https://github.com/mahmoudsajjadi/awesome-ai-coding-tools) (CLI coding agents — special thanks to @xianyu-sheng).

The project demonstrates that **trustworthiness is an architectural property**, not a tuning target.

### [SmartBench](https://github.com/xianyu-sheng/SmartBench) — evidence-constrained code diagnosis

A code-diagnosis workbench that splits responsibility deliberately: language frontends and deterministic analyzers own source facts; the LLM may only *propose* hypotheses; resolvers and validators decide whether a claim binds back to real operations, types, and control flow. Under-supported conclusions stay `unknown`/`abstained` — they are never promoted to findings.

**Recognition:** listed in [awesome-ai-coding-tools](https://github.com/ai-for-developers/awesome-ai-coding-tools#code-review-and-refactoring) under Code Review and Refactoring, merged via [PR #993](https://github.com/ai-for-developers/awesome-ai-coding-tools/pull/993).

**Real bugs found and verified:**
- [stunner #89](https://github.com/firefart/stunner/issues/89) — TURN connection leak (confirmed fixed upstream)
- [qscan #22](https://github.com/qi4L/qscan/issues/22) — SQL database leak on error paths
- [sniproxy #203](https://github.com/mosajjal/sniproxy/pull/203) — process crash from panic in goroutine
- [go-imap #773](https://github.com/emersion/go-imap/pull/773) — malformed APPEND left the client without a tagged response (**fix merged upstream**)
- [webdav #374](https://github.com/hacdias/webdav/pull/374) — CORS early return made "unprotected config" warnings unreachable (**fix merged upstream, 2026-10-24**)
- [Robyn #1432](https://github.com/sparckles/Robyn/issues/1432) — SSE test hygiene issue

**Capability added through this work (2026-10):** counterfactual patch review and engineering trade-off adjudication — SmartBench flags patches that are *worse than the status quo* under the failure they address (e.g. replacing fail-stop with an unbacked retry loop), and labels findings by documented intent, patch risk and reachability before anything is filed upstream.

**Systematic validation on real-world cases:**
- **50/50** regression snapshots pass (25 before/after cases)
- **6 real-world cases from 4 major projects** (Kubernetes, etcd, Prometheus, Python Requests)
- **100% detection (6/6)** on the selected true concurrency bugs and resource leaks
- **40,650** Go type-evidence items; internal grounding **22% → 81%**
- **0 false positives on these 6 controlled before/after cases** — regression-style validation on fixed snapshots (not a blind benchmark over full codebases); includes the unbounded-goroutine pattern behind [CVE-2026-73500](https://nvd.nist.gov/vuln/detail/cve-2026-73500) (etcd TLS DoS)
- Covers: goroutine leaks, channel misuse, constructor error paths, context cancellation failures

Full validation results: [REAL_WORLD_CASES.md](https://github.com/xianyu-sheng/SmartBench/blob/main/REAL_WORLD_CASES.md)

---

## Open-source contributions

**Merged into [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix)** (DeepSeek's official agent framework):

- [#7086](https://github.com/esengine/DeepSeek-Reasonix/pull/7086) — preserve advisory diagnostics without weakening the evidence gate (merged 2026-07-31)
- [#6618](https://github.com/esengine/DeepSeek-Reasonix/pull/6618) — honour `finish_reason=stop` on reasoning-only final answers (merged 2026-07-17)

**Open / under discussion:**

- [NousResearch/hermes-agent #80155](https://github.com/NousResearch/hermes-agent/pull/80155) — gate finalization on active todos; surfaced a boundary that drew maintainer triage and a "facing the same problem" from the community.

---

## Technical focus

**Research interests:**
- Agent harness design: constraint boundaries, evidence gates, and trust semantics
- Reasoning-paradigm comparison and evaluation methodology
- Static analysis + semantic IR for deterministic code understanding
- Cost-efficiency in production LLM applications

**Currently exploring:**
- Cross-language semantic analysis (Python, Go, TypeScript, Rust)
- MCP protocol integration for agent tool ecosystems
- Benchmark design for agent reliability measurement
- Kernel-first agent runtimes: event-sourced ledgers, typed receipts, projection-only state
- Turning evidence into an interface: local, same-session panels driven by read-only query frames

---

## Open to opportunities

**Seeking:** AI Agent / LLM Infrastructure engineering roles (2027 grad, available from July 2027)

**What I bring:**
- Reproducible evaluation methodology (SWE-bench official harness, same-model A/B, committed seeds)
- Adversarial self-review: I probe my own systems for boundary failures and fix them with POCs and regression locks
- Architecture that keeps guarantees consistent between benchmark and production paths
- Cross-stack engineering (Python/Go/C++/TypeScript, static analysis, distributed systems)

---

## Contact

- **GitHub**: [@xianyu-sheng](https://github.com/xianyu-sheng)
- **Email**: 2107644732@qq.com (primary) · xianyu.sheng.research@gmail.com
- **Technical blog**: [掘金 @闲余生](https://juejin.cn/user/1131827254804154)
- **Location**: Chongqing / Chengdu, China (open to relocation)

---

<sub>💡 **Open-source philosophy**: Every claim should be reproducible. Every benchmark should publish its methodology. Every "smart" system should show its work.</sub>

<br/>

<div align="center">

**[⬇️ 下面是中文版介绍 · 中文版 ⬇️](#chinese)**

</div>

---

<a name="chinese"></a>

# 你好，我是 Xianyu Sheng 👋

重邮（CQUPT）计算机科学硕士研究生，2027 届。我做的是 **Agent Harness** —— 决定 AI 智能体的输出"能不能被信任"的那一层运行时。我的工作靠可复现的基准测试、对抗性边界探测和上游贡献来验证，不靠形容词。

这是我所有项目共用的一条设计哲学：

> **让模型思考，让程序裁决。**
> LLM 的输出只是*主张*，只有工具返回的结果才是*证据*。

我反复回到的一个推论是：能力基准测的是模型，但**让结果变得可信的是 harness 本身**。所以我专门做"模型说了话"和"系统能据此行动"之间那一层 —— 约束边界、证据闸门，以及你能亲手复现的评测。

---

## 代表项目

### [Xenon](https://github.com/xianyu-sheng/Xenon) —— Agent Harness

一个用于运行、约束和评测 AI 编程智能体的开源运行时。核心贡献在**架构层面**：把"约束"和"验证"当一等公民，让它们位于推理与工具执行*之间*，而不是事后补丁。

**为什么重要：** 多数智能体项目用基准测试证明能力，然后交给用户一个不一样的系统。Xenon 再往前一步，把「做完了」这个**断言本身**变成架构对象：单循环、唯一提交者是 finalizer、主张必须绑到回执、账本可逐字节回放。下面的数字均来自项目自己的 harness，协议与逐次产物公开。

**关键结果：**
- **v1.1（2026-11-16）**：证据从「要读」变成「要看」。`xenon --dashboard` 把**同一个内核会话**交给一组只监听回环地址、带每进程 token 的面板：总览 / Diff / 执行过程 / 证据链，≥1400px 四宫格、以下折叠成标签页；两边都能输入、都能审批。本版还用「真实前端跑真实任务」关掉了两个验证缺口：点名要读的回合不会再被改判成闲聊、凭记忆作答（它走只读工具轮；没做的验证在角标上写 `partial`，不写 `verified`），「先不要改任何文件」也不会再为那个文件开出 `file_changed` 债务。九个真实任务场景全部从发布入口进入：**54/54** 断言通过，墙钟与真实计费一并记录。
- **v1.0（2026-11-12）**：harness 现在接管**每一轮**。七个同构的「引擎」收敛为一个 `LoopRuntime` + 阶段配置（`direct` / `plan-execute`；`react` 是 `direct` 的别名）；纯对话与工具任务写进同一条只追加账本。崩溃恢复精确到调用——`tool_started` 没有回执就标记为「结果未知」并开债务，**绝不自动重放**。凭证静态加密（Windows DPAPI，可选 keyring），配置按 用户 → 项目 → 环境变量 → CLI 分层，沙箱后端（process / Docker / WSL）是 fail-closed 的 seam，TypeScript（Ink）界面构建产物随 wheel 分发。Xenon 还能**作为 MCP server**运行（`xenon mcp-serve`：跑任务 / 读证据 / 审计记录），并用 Claude Code 2.1.319 做了端到端验证，原始握手记录公开。
- **SWE-bench_Lite**（deepseek-v4-flash，120 步，官方 harness，盲测 —— 不给测试补丁、不给测试名提示）：在冻结的 30 题样本（seed 20260729）上三次运行平均 **62.2%**，在零重叠的留出样本（seed 20261016）上为 **52.2%**。上一代（v0.8.5）在同一批两个样本上分别是 63.3% 和 46.7% —— 两个样本之间符号翻转，说明原样本带有调参痕迹，因此应采信留出集上的数字。**适用范围：** 这批数据记录于 2026-10-16，1.0 的内核路径**尚未**重跑；宁可写明这一点，也不暗示一个当前分数。（已作废：v0.8.2 的"40.0% instance-level"是五引擎并集；另外 2026-10 之前的部分 v0.8.3+ 运行把测试名注入进了 prompt。）方法、清单、逐次结果与 sha256 校验归档见 [EVAL_RESULTS.md](https://github.com/xianyu-sheng/Xenon/blob/main/docs/EVAL_RESULTS.md)。
- **安全加固（v0.8.5）**：通过系统化的边界探测，发现并修复了两个真实的沙箱逃逸 —— 路径围栏的符号链接绕过 + 运行时绑定缺口。每个都配了 POC、有效性自检（回滚后必须失败）和回归测试，并做了端到端验证。
- **内核架构**：一个 `LoopRuntime`、一个只追加账本、一套只读投影。能力目录（read/search/discover/edit/verify/vcs/shell/remote）、类型化回执、V0/V1/V2 三级验证、主张→事实绑定、V2 覆盖审计、一次性审批、MCP 按工具生成的 ToolSpec（**双向**：客户端与服务端），以及一个负责交付提交（含预检审计 / 回滚）的 finalizer。
- **工程**：Python 3.10–3.12 上 4,231 条测试通过（100 跳过）、内核纯度守卫、文档引用守卫，以及一个扫字符串字面量（含跨行 docstring）的词汇守卫，防止退役的设计语言回流；每次改动补丁覆盖率门禁 100%；哈希链尾部校验、真实 TTY 审批/计划记录、真实 ConPTY 的双轮自进化验收，以及可复现的交付失败 / 回滚测试。

<p align="center">
  <img src="https://raw.githubusercontent.com/xianyu-sheng/Xenon/v1.1.1/docs/evidence/component-matrix/img/dashboard-grid.png" alt="两轮真实任务后的 Xenon 面板：只读轮证据为 partial，Diff 显示已验证的 calc.py 补丁，执行过程显示哈希链，证据链完整" width="820">
</p>
<p align="center"><sub>真实 ConPTY 里跑发布版 TypeScript 前端的两个回合，截自活页面——不是设计稿。第 1 轮只读、没跑测试，证据为 <code>partial</code>；第 2 轮改文件 + 经审批运行 pytest，证据 <code>verified</code>，并带交付 commit。</sub></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/xianyu-sheng/Xenon/v1.1.1/docs/evidence/component-matrix/img/dashboard-tabs.png" alt="同一会话在 1400px 以下：面板折叠成标签页，总览显示各模型 token、耗时、费用与缓存命中率" width="820">
</p>
<p align="center"><sub>同一会话在 1400px 以下——标签布局，总览里是刚跑完那一轮的各模型 token、费用与缓存命中率。</sub></p>

**收录情况：** 被 [Awesome-MCP-ZH](https://github.com/yzfly/Awesome-MCP-ZH)（MCP 客户端 → 可验证终端编程智能体）、[awesome-opensource-ai](https://github.com/alvinreal/awesome-opensource-ai)（Agentic AI & Multi-Agent Systems → Autonomous Coding Agents）、[awesome-mcp-lists](https://github.com/collabnix/awesome-mcp-lists)（Collabnix；MCP Clients → Command Line Tools）、[awesome-ai-coding-tools](https://github.com/mahmoudsajjadi/awesome-ai-coding-tools)（CLI coding agents —— 特别感谢 @xianyu-sheng）收录。

这个项目想说明的是：**可信性是一种架构属性，不是一个调参目标。**

### [SmartBench](https://github.com/xianyu-sheng/SmartBench) —— 证据约束的代码诊断

一个代码诊断工作台，职责被刻意拆开：语言前端和确定性分析器负责源事实；LLM 只能*提出*假设；解析器和校验器决定一个主张能否绑定回真实的操作、类型和控制流。证据不足的结论保持 `unknown` / `abstained` —— 它们永远不会被升级成"发现"。

**收录情况：** 被 [awesome-ai-coding-tools](https://github.com/ai-for-developers/awesome-ai-coding-tools#code-review-and-refactoring) 的 Code Review and Refactoring 分类收录，对应 [PR #993](https://github.com/ai-for-developers/awesome-ai-coding-tools/pull/993)。

**已发现并验证的真实 bug：**
- [stunner #89](https://github.com/firefart/stunner/issues/89) —— TURN 连接泄漏（上游已确认修复）
- [qscan #22](https://github.com/qi4L/qscan/issues/22) —— 错误路径上的 SQL 数据库泄漏
- [sniproxy #203](https://github.com/mosajjal/sniproxy/pull/203) —— goroutine 内 panic 导致进程崩溃
- [go-imap #773](https://github.com/emersion/go-imap/pull/773) —— 畸形 APPEND 让客户端收不到带 tag 的响应（**修复已合并上游**）
- [webdav #374](https://github.com/hacdias/webdav/pull/374) —— CORS 提前返回让"配置未受保护"的警告变成不可达代码（**修复已合并上游，2026-10-24**）
- [Robyn #1432](https://github.com/sparckles/Robyn/issues/1432) —— SSE 测试的卫生问题

**由此项工作新增的能力（2026-10）：** 反事实补丁评审与工程权衡裁决 —— SmartBench 会标记那些在它所针对的故障下*比现状更糟*的补丁（例如把 fail-stop 换成没有依据支撑的 retry loop），并在向上游提交之前，按文档化意图、补丁风险和可达性给结论打标签。

**在真实案例上的系统化验证：**
- **50/50** 回归快照通过（25 组 before/after）
- **6 个来自 4 个大型项目的真实案例**（Kubernetes、etcd、Prometheus、Python Requests）
- 在所选取的并发 bug 和资源泄漏上 **100% 检出（6/6）**
- **40,650** 条 Go 类型证据；内部 grounding 从 **22% → 81%**
- 在这 6 组受控 before/after 案例上 **0 误报** —— 这是在已修复快照上做的回归式验证（不是覆盖全代码库的盲测）；其中包含 [CVE-2026-73500](https://nvd.nist.gov/vuln/detail/cve-2026-73500)（etcd TLS DoS）背后的无界 goroutine 模式
- 覆盖范围：goroutine 泄漏、channel 误用、构造函数错误路径、context 取消失败

完整验证结果：[REAL_WORLD_CASES.md](https://github.com/xianyu-sheng/SmartBench/blob/main/REAL_WORLD_CASES.md)

---

## 开源贡献

**已合并进 [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix)**（DeepSeek 官方 agent 框架）：

- [#7086](https://github.com/esengine/DeepSeek-Reasonix/pull/7086) —— 在不削弱证据闸门的前提下保留建议性诊断（2026-07-31 合并）
- [#6618](https://github.com/esengine/DeepSeek-Reasonix/pull/6618) —— 纯推理式最终回答尊重 `finish_reason=stop`（2026-07-17 合并）

**开放中 / 讨论中：**

- [NousResearch/hermes-agent #80155](https://github.com/NousResearch/hermes-agent/pull/80155) —— 用未完成的 todo 作为 finalization 的闸门；暴露出一个边界问题，引来维护者 triage，以及社区里"我们也遇到同样问题"的反馈。

---

## 技术方向

**研究兴趣：**
- Agent harness 设计：约束边界、证据闸门、信任语义
- 推理范式比较与评测方法论
- 静态分析 + 语义 IR 用于确定性代码理解
- 生产级 LLM 应用的成本效率

**正在探索：**
- 跨语言语义分析（Python、Go、TypeScript、Rust）
- 面向智能体工具生态的 MCP 协议集成
- 面向智能体可靠性度量的基准设计
- 内核优先（kernel-first）的智能体运行时：事件溯源账本、类型化回执、仅投影状态
- 把证据做成界面：本地、同会话、由只读查询帧驱动的面板

---

## 求职意向

**寻求：** AI Agent / LLM 基础设施方向的工程岗位（2027 届，2027 年 7 月起可入职）

**我能带来的：**
- 可复现的评测方法论（SWE-bench 官方 harness、同模型 A/B、提交随机种子）
- 对抗性自我评审：主动探测自己系统的边界失效，并用 POC 和回归锁把它修死
- 让基准路径与生产路径保持同一套保证的架构能力
- 跨栈工程能力（Python / Go / C++ / TypeScript、静态分析、分布式系统）

---

## 联系方式

- **GitHub**：[@xianyu-sheng](https://github.com/xianyu-sheng)
- **邮箱**：2107644732@qq.com（主） · xianyu.sheng.research@gmail.com
- **技术博客**：[掘金 @闲余生](https://juejin.cn/user/1131827254804154)
- **所在地**：中国 重庆 / 成都（可接受异地）

---

<sub>💡 **开源信条**：每个结论都应当可复现。每个基准都应当公开方法论。每个"聪明"的系统都应当展示它的推导过程。</sub>

<br/>

<div align="center">

**[⬆️ 回到顶部 / English ⬆️](#english)**

</div>
