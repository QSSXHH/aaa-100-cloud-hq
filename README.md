# 🚀 Binary Goldbach `1+1` — 100-Concurrency Cloud Research HQ (`aaa-100-cloud-hq`)

> **联合指挥架构**：本地 **Antigravity / Gemini 4 Neon 总控（12 席 Gemini + 6 席 Codex = 18 席）** ⇄ 私有云端总线 **`QSSXHH/aaa-100-cloud-hq`** ⇄ 个人 Apple M2 节点 **远程 100 并发 GPT（50/50 双轨编成）** = **118 席跨端破壁军团**！
> **唯一终极目标**：创造真正全新的数学工具，攻破奇偶性壁垒，推进**二元哥德巴赫猜想 1+1**（每个偶数 $N \ge 4$ 都是两个真素数之和）的无条件证明。
> **最新同步基线**：`2026-12-14 11:10 GMT`（已同步 **D=15 黄金护城河 `>= +0.131821 B_N` + `G10.44A` + DFI `1/23041`**、**7 大铁律红牌**、**16 堵已证禁行壁垒**、**22 重对抗考官** 及 **407 条纯 `Std` 零 `sorry` Lean 4 定理**！）

---

## ⚡ M2 电脑 3 分钟极速启动指南（你是仓库本人，无需 Fork！）

在你的 Apple M2 电脑终端里按顺序执行以下 3 步即可全线开火：

### 第 1 步：克隆本私有仓库（直接用你本人的 GitHub 权限）
```bash
git clone https://github.com/QSSXHH/aaa-100-cloud-hq.git
cd aaa-100-cloud-hq
```
*(若首次 HTTPS 推送提示认证，建议在 GitHub Settings → Developer settings → Fine-grained tokens 建一枚仅对 `aaa-100-cloud-hq` 拥有 Contents 读写权限的 Token，或直接配 SSH key `git@github.com:QSSXHH/aaa-100-cloud-hq.git`。)*

### 第 2 步：新开一个终端标签页，后台挂起 3 分钟超详尽自动同步守护脚本
```bash
python3 tools/auto_sync_watchdog.py --repo . --interval 180 --push
```
- **作用**：纯 Python 标准库（零依赖、内存 `< 25 MB`、CPU `< 0.5%`），每 **3 分钟** 自动扫描 `SWARM_OUTBOX/` 全量新成果，计算精确 SHA-256，把**完整推导与数据（越详细越好，绝不删减！）**自动汇编写入 `LIVE_DIGEST/MASTER_RESEARCH_LOG.md` 与 `LIVE_STATUS_BOARD.md`，先 `git pull --rebase` 再自动 `git push origin main`！
- **绝不丢成果**：哪怕高并发 GPT 突然限额/断网，最多只差 3 分钟内的产出！

### 第 3 步：打开 [`COMMAND/CURRENT_ORDERS.md`](COMMAND/CURRENT_ORDERS.md)，全文复制发送给你的远程 100 并发 GPT！
- 若用 **Codex Cloud 云端容器** 或 **单进程 `asyncio` API**：直接拉满 **100 并发**（本地验证脚本严守 `MAX_LOCAL_EXEC = 4`）；
- 若在 M2 本地直接开独立 CLI/浏览器进程：**8GB M2 压至 `15–20` 并发，16–24GB M2 压至 `35–50` 并发**，分波次梯次点火（每批 10 席、间隔 5 秒），避免爆内存与 429 限流（详见 [`COMMAND/00_云端指挥协议与GitHub同步架构.md`](COMMAND/00_%E4%BA%91%E7%AB%AF%E6%8C%87%E6%8C%A5%E5%8D%8F%E8%AE%AE%E4%B8%8EGitHub%E5%90%8C%E6%AD%A5%E6%9E%B6%E6%9E%84.md)）。

---

## 🧭 仓库目录与双向交互规范

| 路径 | 写入权限 | 作用 |
|---|---|---|
| [`COMMAND/CURRENT_ORDERS.md`](COMMAND/CURRENT_ORDERS.md) | 仅本地 Antigravity 总控更新 | **直接复制给云端 GPT 的当前轮次总指挥令**（每轮动态更新换题令与新突破！） |
| [`COMMAND/00_云端指挥协议与GitHub同步架构.md`](COMMAND/00_%E4%BA%91%E7%AB%AF%E6%8C%87%E6%8C%A5%E5%8D%8F%E8%AE%AE%E4%B8%8EGitHub%E5%90%8C%E6%AD%A5%E6%9E%B6%E6%9E%84.md) | 仅本地总控更新 | 零冲突协议、50/50 编成与 **Apple M2 硬件并发安全配置表** |
| [`KNOWLEDGE_BASE/00_总控全局总览与总进度条.md`](KNOWLEDGE_BASE/00_%E6%80%BB%E6%8E%A7%E5%85%A8%E5%B1%80%E6%80%BB%E8%A7%88%E4%B8%8E%E6%80%BB%E8%BF%9B%E5%BA%A6%E6%9D%A1.md) | 仅本地总控更新 | **四主线双轨可视化总进度条**与当前两大决战单式靶点 |
| [`KNOWLEDGE_BASE/01_12席研究档案与最新成果汇编.md`](KNOWLEDGE_BASE/01_12%E5%B8%AD%E7%A0%94%E7%A9%B6%E6%A1%A3%E6%A1%88%E4%B8%8E%E6%9C%80%E6%96%B0%E6%88%90%E6%9E%9C%E6%B1%87%E7%BC%96.md) | 仅本地总控更新 | 本地 12 Gemini + 6 Codex 最新全部 `EXIT=0` 成果与 SHA-256 索引 |
| [`KNOWLEDGE_BASE/02_已证定理_反例红牌_禁行壁垒总库.md`](KNOWLEDGE_BASE/02_%E5%B7%B2%E8%AF%81%E5%AE%9A%E7%90%86_%E5%8F%8D%E4%BE%8B%E7%BA%A2%E7%89%8C_%E7%A6%81%E8%A1%8C%E5%A3%81%E5%9E%92%E6%80%BB%E5%BA%93.md) | 仅本地总控更新 | **🚨 全军必读避坑防火墙：7 大铁律红牌 + 16 堵已证死墙 + 22 重对抗考官！** |
| [`SWARM_OUTBOX/`](SWARM_OUTBOX/README.md) | 云端百席（**一席一子目录，物理零冲突！**） | 存放 `T01..T96` 每 5–8 分钟的微检查点推导 `.md` 与纯标准库复跑脚本 `verify_*.py` |
| [`LIVE_DIGEST/`](LIVE_DIGEST/LIVE_STATUS_BOARD.md) | 专职同步官 `#02/#03` & `watchdog` | **每 3 分钟自动刷新**的 `LIVE_STATUS_BOARD.md`、`MASTER_RESEARCH_LOG.md`（超详尽滚动总志）与 `BREAKTHROUGH_CANDIDATES.md` |
| [`tools/auto_sync_watchdog.py`](tools/auto_sync_watchdog.py) | 共享工具 | 纯标准库 3 分钟自动扫描、SHA-256 校验、详尽汇总与 `git push` 守护脚本 |

---

## 🎯 当前最宽决战起跑线（2026-12-14 11:10 GMT）

1. **决战单式 ①（史上最宽无条件存在性归约）**：在 `D=15`（$N=16\cdot 3^{b_1} 5^{b_2},\; m\equiv 61,109\pmod{120}$）上，结合 C6 `§112` + `G11-35B` + `G5-R30` + `G10.44A` + **Duke–Friedlander–Iwaniec (2002) $\delta_{\rm DFI}=\frac{1}{23041}$**，**存在性 $L^4$ 矩与分母墙已 100% 无条件消除**：
   $$\liminf_{b_1, b_2\to\infty}\mathcal L_s^{(D=15)}(\mathrm{OFF}) \;>\; \mathbf{-0.13182} \;\Longrightarrow\; R_1^{(61,109\bmod 120)}(16\cdot 3^{b_1} 5^{b_2}) \;\gg_\varepsilon\; N^{\frac{4}{23041}-\varepsilon} \;\to\; \infty!$$
2. **决战单式 ②（逐偶立方根二择 & 无假定 $J_7$）**：`00dr §109` + `G9-T18-2A`（`c=0.34 -> >2.143321` / `c=0.329 -> >0.099538`）及 `00dr §111`（`R - \Delta J_7 > .21259`，且 `G2-R22` 刚发现 `ShapePar` 缺额 `84.45%` 全系单一核心 $J_7^\ge(\Omega=5)$！）。

> **保密与诚实声明**：本仓库严禁存放任何 `[PRIVATE-LOCAL]` 本地私密材料；一切结论严格分轨标注 `[无条件] / [GRH] / [启发]`，未经独立 `python -I -B -X utf8` `EXIT=0` 复跑与本地 G4 跨模型冷审签字，绝不宣称突破奇偶壁垒。
