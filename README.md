# ZhangYvJing

Systems leaner building deterministic runtimes, high-throughput gateways, and execution security boundaries for long-running autonomous agents.

### Systems
- **[Sakura](https://github.com/Vist233/Sakura)** — Embeddable TypeScript coding agent harness and runtime guardrails. 18.67h unattended runs (832M tokens, 99.1% cache hit), 86.36% Pass@1 on TerminalBench 2.1, and tool-call security auditing (38 high-risk ops blocked across 5,080 real calls, 0.20% FP).
- **[LLM API Gateway](REPO_URL)** — High-concurrency OpenAI-compatible gateway in Go. Single-pass byte scanning (0.7µs), Rendezvous Hashing for KV-cache affinity (80.1% hit rate), 6k r/s streaming on 4 vCPU, and formally verified zero-overspend billing (59M execution traces).
- **[infinity_Agents](https://github.com/Vist233/infinity_Agents)** — Evaluator-driven parallel multi-agent engine on Sakura. Hint-guided search cuts token cost by 57% while retaining 98.7% peak score; 6,004 model requests with zero drops.

**Focus:** Agent Runtime Infra · KV-Cache Aware Routing · Tool Execution Security · Formal Verification

[X](https://x.com/zhangyvjing233) · [Website](https://zhangyvjing.com) · [Email](mailto:zhangyvjing@outlook.com)
