# SWARM_OUTBOX — 一席一目录零冲突交付规范

所有云端并发执行席（`T01` – `T96`）**严禁**改写其他席位的目录或共享文件！

## 命名规范
- 左翼数学新工具攻坚（`T01–T48`）：例如 `SWARM_OUTBOX/T01_D15_w3_bilinear/`、`SWARM_OUTBOX/T09_frey_2selmer/`、`SWARM_OUTBOX/T15_mollified_K8/` …
- 右翼程序开发与工程（`T49–T96`）：例如 `SWARM_OUTBOX/T49_D15_scanner/`、`SWARM_OUTBOX/T61_gauntlet_22/`、`SWARM_OUTBOX/T81_lean4_factory/` …

## 每席微检查点（每 5–8 分钟必落盘！）
每席产出两类文件：
1. `YYYYMMDD_HHMM_<topic>_checkpoint.md` — **越详细越好！** 必须包含：完整数学定义与量词、逐行推导与中间引理、精准失败/撞墙坐标、完整数值表与下一步接续指令；
2. `verify_<topic>.py` — 100% 纯 Python 标准库自包含验证脚本（单次 `< 30s`，`python3 -I -B -X utf8` 实跑 `EXIT=0`）。

后台守护脚本 `tools/auto_sync_watchdog.py` 与专职同步官 `#02/#03` 将每 **3 分钟** 自动扫描本目录并将全部新成果无删减推上 `QSSXHH/aaa-100-cloud-hq`！
