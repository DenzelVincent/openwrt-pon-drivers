# airoha-xpon 补丁与优化记录（main）

起始：2026-11-15
上游：`pbs05/openwrt-pon-drivers`，对比基准 `upstream/main bea1486fc6`（2026-12-23 拉取）。
范围：本表只记录 `main` 相对上游实际保留的改动。固件侧见 PonWrt 台账，用户态见 userspace 同名文档。

记录规范：

- 本分支只记录相对上游的优化；chore、文档整理合并成一行。
- 表列：优化项、优化方案简介、关联提交、验收状态、验收说明。
- 验收状态列只记录实机验证结果（`已验收`/`待验收`，括号内可注场景）；其余记 `—`。
- 关联提交均指向 `main` 的实际提交；旧分支仅作为验证证据引用，不混入当前分支历史。

## 一、相对上游

| 优化项 | 优化方案简介 | 关联提交 | 验收状态 | 验收说明 |
|---|---|---|---|---|
| PLOAMd IRQ 锁竞争 + AES 切换超时传播 | PLOAMd 排空固定按 `state_lock -> ploam_lock` 获取；线程化 IRQ 用 `mutex_trylock()`，取不到状态锁时交给 `link_work` 排空。AES 密钥切换轮询超时返回 `-ETIMEDOUT`，不再误报成功 | `dfec630319` | 待验收 | 旧 `main` 的同实现已实机运行；重建后的 `main` 尚未编译。验收时确认 PLOAMd 事件不丢、AES 切换失败能上报 |
| XG-PON MBI RX 溢出风暴自愈（启用上游实现） | 采用上游 #21 的 `rx_mbi_threshold` 机制：10 秒窗口内累计 header/payload overrun，达到阈值后由 `link_work` 复位 MAC epoch；本地在 Makefile 通过 `MODPARAMS` 设 `rx_mbi_threshold=32` 默认启用，并在 debugfs 保留 overrun 与 `mbi_reset` 计数 | `b408c63fca` | 待验收（旧 main 已实际自愈） | 旧 `main` 的本地实现于 11-23 风暴中触发自愈，PPPoE 中断约 89 秒后恢复；上游 [pbs05/ponwrt#49](https://github.com/pbs05/ponwrt/issues/49) 记录两型号约 17.6 秒自动恢复。改用上游实现后尚未编译实机验收。该逻辑是兜底不是根因修复；正常态 overrun 应恒为 0 |
| 忽略 IDE 与临时目录 | 仓库根 `.gitignore` 忽略 `.idea/`、`.vscode/`、`.vs/`、`tmp/` | `b203809efe`、`a93d8802f6` | — | 仅仓库整理，不进固件 |

合并上游后 `airoha-xpon` 包版本为 74（本地 PLOAMd/AES 修复 + 启用上游 MBI 恢复）。

## 二、未迁入

- MBI 首故障快照、250ms 预故障环形观测、PON RX 环水位与 GDM2 丢包采样仍只保留在旧 `main`；其中环/GDM2 采样依赖 PonWrt 的 951，未与自愈混迁。

## 三、待办

- 编译重建后的 `main` 后实机核对 PLOAMd/AES 与自愈触发路径，并确认 `mac` debugfs 的 overrun/reset 计数。
- 下次 MBI 卡死时保留日志与计数；若需要定段根因，再单独迁入 250ms 环形观测组。
- 新增优化按规范追加一行。
