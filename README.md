<div align="center">

[English](#english) · [中文版](#chinese)

</div>

---

<a name="english"></a>

## Hi, I'm Xianyu Sheng 👋

M.S. in Computer Science @ CQUPT (Class of 2027). I build AI agent systems where **evidence, not the model, decides what ships**.

**🔍 Open to AI Agent / AI Application Engineering roles** — 川渝 preferred, open to Hangzhou / Guangzhou / Shenzhen / remote. 📫 [2107644732@qq.com](mailto:2107644732@qq.com)

> A model's output is a hypothesis — it only becomes fact when it binds to concrete evidence.

### SmartBench — evidence-constrained code diagnosis

Deterministic analyzers own the source facts; the LLM may only propose hypotheses; resolvers and validators decide whether a hypothesis binds back to real operations, types and control flow. What can't be bound stays `unknown` / `abstained`.

- **6 upstream reports, 3 accepted** — go-imap & webdav PRs merged, stunner fix confirmed; qscan / sniproxy / Robyn reported.
- **50/50** regression snapshots · **6/6** real-world reproductions · Go type evidence **40,650** items (grounding 22% → 81%).
- Listed in Awesome Testing & Awesome AI Coding Tools.

### [Xenon](https://github.com/xianyu-sheng/Xenon) — agent verification layer

I built Xenon to check what a coding agent actually changed. It compares session logs with Git, records tool receipts in an append-only ledger and exposes the evidence through MCP.

- **[Xenon Review in action](https://github.com/xianyu-sheng/Xenon/actions/runs/50469876464)** checked six declared paths against Git and MCP on Xenon’s own main branch. Path checks use no LLM. [CI](https://github.com/xianyu-sheng/Xenon/actions/workflows/ci.yml) tests behavior on Linux, Windows and macOS.
- Found & fixed **two real sandbox escapes** via systematic boundary probing.
- Featured in Awesome-MCP-ZH, awesome-opensource-ai, awesome-mcp-lists & awesome-ai-coding-tools.

📫 [2107644732@qq.com](mailto:2107644732@qq.com) · [Xenon](https://github.com/xianyu-sheng/Xenon) · [SmartBench](https://github.com/xianyu-sheng/SmartBench)

---

<a name="chinese"></a>

## 你好，我是 Xianyu Sheng 👋

计算机硕士 @ CQUPT（2027 届）。我做 AI Agent 系统——**由证据、而非模型，决定什么能交付**。

**🔍 求职：AI Agent / AI 应用开发** — 川渝优先，可接受杭州 / 广州 / 深圳 / 远程。📫 [2107644732@qq.com](mailto:2107644732@qq.com)

> 模型提出的只是假设；是否成立，取决于能否绑定到具体证据。

### SmartBench — 证据约束的代码诊断

确定性分析器拥有源码事实；LLM 只能提出假设；resolver / validator 决定假设能否绑定回真实的操作、类型与控制流。绑不上的结论保持 `unknown` / `abstained`。

- **6 个上游报告、3 个已被采纳** — go-imap、webdav 的 PR 已合并，stunner 修复已确认；qscan / sniproxy / Robyn 已上报。
- **50/50** 回归快照 · **6/6** 真实复现 · Go 类型证据 **40,650** 项（grounding 22% → 81%）。
- 收录于 Awesome Testing 与 Awesome AI Coding Tools。

### [Xenon](https://github.com/xianyu-sheng/Xenon) — Agent 验证层

我开发 Xenon，是为了核对编程 Agent 实际改了什么。它将会话日志与 Git 对照，把工具回执写入只追加账本，并通过 MCP 提供核验结果。

- **[Xenon Review 实例](https://github.com/xianyu-sheng/Xenon/actions/runs/50469876464)** 在本项目主分支上对照 Git 和 MCP，核对了提交声明的 6 个文件路径。路径核验无需调用模型，行为测试由 [Linux、Windows 和 macOS 上的 CI](https://github.com/xianyu-sheng/Xenon/actions/workflows/ci.yml) 执行。
- 通过边界探测发现并修复 **两个真实沙箱逃逸**。
- 收录于 Awesome-MCP-ZH、awesome-opensource-ai、awesome-mcp-lists 与 awesome-ai-coding-tools。

📫 [2107644732@qq.com](mailto:2107644732@qq.com) · [Xenon](https://github.com/xianyu-sheng/Xenon) · [SmartBench](https://github.com/xianyu-sheng/SmartBench)
