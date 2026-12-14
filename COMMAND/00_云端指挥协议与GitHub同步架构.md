# 云端 100 并发 GPT 跨机指挥协议与 GitHub 高频同步架构

> **云端指挥总仓**：**`https://github.com/QSSXHH/aaa-100-cloud-hq`**（指挥官本人私有仓库，**无需 Fork**，在你的 Apple M2 电脑上直接克隆并沿 `main` 分支双向 `git pull --rebase && git push` 即可！）
> **设计目标**：让运行在你个人 Apple M2 电脑上的远程高并发 GPT 账号（与本地 18 席研究主力物理隔离）在短时间内拉满高并发冲刺新数学工具与程序开发，同时**零合并冲突、防断线丢成果、每 3 分钟将越详细越好的研究资料自动推回 GitHub**，与本地 Antigravity 总控 + 12 Gemini + 6 Codex 形成 **118 席联合科研军团**！

---

## 一、零冲突双向云端总线架构（私有仓 `QSSXHH/aaa-100-cloud-hq`）

1. **物理级零写冲突（「一席一独立子目录」）**：
   - 全部并发执行席只写各自目录 `SWARM_OUTBOX/T01_*` … `SWARM_OUTBOX/T96_*`，绝不同时改写共享文件！
2. **极速双向指挥**：
   - **下行指令（本地 Antigravity 总控 → M2 远程百席）**：本地总控更新 `COMMAND/CURRENT_ORDERS.md` 与 `KNOWLEDGE_BASE/*.md` 并推上 `QSSXHH/aaa-100-cloud-hq`；M2 端每 5 分钟 `git pull --rebase origin main` 即收最新红牌、新突破与换题令！
   - **上行成果（M2 远程百席 → 本地总控）**：专职同步官 Seat `#02/#03` + 后台守护脚本 `python3 tools/auto_sync_watchdog.py --repo . --interval 180 --push` **每 3 分钟自动扫描、算 SHA-256、汇编超详尽滚动总志 `LIVE_DIGEST/MASTER_RESEARCH_LOG.md` 并 `git push`**！
3. **绝对隐私隔离**：本仓库为 **Private**，且**严禁上传**任何带 `[PRIVATE-LOCAL]` 标记的本地私密文档或 `dot_goldbach_20261213` 目录内容。

---

## 二、仓库标准目录结构

```text
aaa-100-cloud-hq/                         # https://github.com/QSSXHH/aaa-100-cloud-hq (Private)
├── README.md                             # 总览说明、M2 电脑 3 步上手与当前总进度条
├── COMMAND/
│   ├── CURRENT_ORDERS.md                 # 【仅本地总控更新】当前轮次百席总指挥令（直接复制给 GPT！）
│   └── 00_云端指挥协议与GitHub同步架构.md  # 本协议与 Apple M2 硬件并发安全表
├── KNOWLEDGE_BASE/                       # 【仅本地总控更新，百席开工必读】
│   ├── 00_总控全局总览与总进度条.md
│   ├── 01_12席研究档案与最新成果汇编.md
│   └── 02_已证定理_反例红牌_禁行壁垒总库.md  # 7 红牌 + 16 死墙 + 22 重考官避坑防火墙
├── SWARM_OUTBOX/                         # 【一席一目录，绝对零冲突！】
│   ├── T01_... / ... / T96_...           # 每席每 5–8 分钟写带时间戳的详细推导 + verify_*.py
├── LIVE_DIGEST/                          # 【专职同步官 #02/#03 & watchdog 每 3 分钟刷新】
│   ├── LIVE_STATUS_BOARD.md              # 实时看板：各席产出数、红绿灯与最新时间
│   ├── MASTER_RESEARCH_LOG.md            # 【核心宝库】无截断超详尽滚动研究总志
│   └── BREAKTHROUGH_CANDIDATES.md        # 突破候补榜单（供本地 G4/G5 优先冷审！）
└── tools/
    └── auto_sync_watchdog.py             # 纯标准库 3 分钟自动扫描、校验、汇总并 git push
```

---

## 三、Apple Silicon 小 M2 电脑运行 100 并发的安全硬件指南（必看！）

在你的个人 **Apple M2 电脑（MacBook Air / Mac Mini，8GB / 16GB / 24GB 内存，8 核 CPU = 4 性能核 + 4 能效核）** 上跑 100 并发：**完全可行，但必须把「云端 LLM 网络并发」和「本地计算并发」解耦**！

| 运行模式 | M2 本地内存占用 | 8GB M2 安全上限 | 16GB–24GB M2 安全上限 | 实操建议 |
|---|---|---|---|---|
| **模式 A（最推荐！）：OpenAI Codex Cloud 云端容器并发** | 仅浏览器 + 1 个 `auto_sync_watchdog.py`（`< 30 MB`） | **100 并发稳如泰山！** | **100 并发稳如泰山！** | 算力全在云端，M2 零发热零压力！ |
| **模式 B（推荐！）：单进程异步 Python (`asyncio`) 调 API 跑 100 协程** | 单进程 `< 400 MB` | **80–100 并发安全！** | **100 并发轻松安全！** | **强制信号量 `MAX_LOCAL_EXEC = 4`**：100 协程同时思考，但同时跑本地 Python/Lean 脚本不超过 4 个（贴合 4 颗性能核）！ |
| **模式 C（慎用直接拉满）：本地开 100 个独立 Codex CLI / Node / 浏览器进程** | 单进程 `150–300 MB`，100 个 = **`15–30 GB` 必爆 Swap！** | **严格压至 `15–20` 并发** | **严格压至 `35–50` 并发** | 勿开 100 个重 CLI 进程！分波次轮转或切模式 A/B 更快更稳！ |

### M2 电脑必做 3 条防爆措施
1. **梯次点火防 429 限流**：每批点火 10 席、间隔 5 秒（50 秒内平顺拉满），勿在 T=0 秒同时发 100 个首包；
2. **插电散热 + 本地验证限速**：垫高底部散热，单次验证脚本 `< 30s`，同时执行数 **`<= 4`**；
3. **后台 3 分钟同步守护几乎零开销**：`auto_sync_watchdog.py` 仅占 `< 25 MB` 内存、`< 0.5%` CPU，全天候稳挂后台！

---

## 四、50 / 50 百席作战编成（详见 `COMMAND/CURRENT_ORDERS.md`）
- **4 席中枢**（计入总编制 100）：`#01` 远程总调度官、`#02–#03` 专职高频详尽文档同步官 ×2（每 3–5 分钟必推网）、`#04` 红牌质检与防重守门员；
- **左翼 48 席（含 `#01/#04` = 50 席）**：纯新数学工具创造（`D=15` 高分母 `w>=3` 复合层、Frey 2-同源 Selmer × Heath-Brown 零神谕 Jacobi 和、Iwaniec–Sarnak 短磨光 $\widehat K_8^{\rm moll}$、`00dr §109/111` 破 `ShapePar`、张量切片秩与 Gowers $U^3$、高秩自守与非交换几何、$p$-进与 Iwasawa、自由概率与自旋玻璃、$\mathbb F_q[T]$ 转译、野生跨学科脑洞）；
- **右翼 48 席（含 `#02/#03` = 50 席）**：大规模数值探索与符号发现、22 重对抗考官自动红队平台、零浮点纯 `Fraction` 优化器、Lean 4 纯 `Std` 零 `sorry` 自动化工厂、云端同步与看板工程。
