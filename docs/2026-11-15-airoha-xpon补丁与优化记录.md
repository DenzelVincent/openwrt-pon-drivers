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
| XG-PON MBI RX 风暴保持 O5 恢复 | 风暴计数改用 32 次/60s 累计兜底并默认 `rx_mbi_threshold=32`；恢复时参考原厂 `gpon_err_reset(0)`：不等待 `MBI_RX_STOP_DONE`，软复位 MAC 并脉冲 FE GDM2 `mbi_rx_terminate`，保留 O5/密钥/分配状态 | `f531b40fc9` | 待验收 | 2026-12-23 实机日志确认 27 分钟无自愈且 `0x1fb51520=0x06060000` aging 已生效；新路径尚未经过风暴验证，需确认恢复后 PPPoE 不中断/不触发 OLT Deactivate |
| 忽略 IDE 与临时目录 | 仓库根 `.gitignore` 忽略 `.idea/`、`.vscode/`、`.vs/`、`tmp/` | `b203809efe`、`a93d8802f6` | — | 仅仓库整理，不进固件 |

合并上游后 `airoha-xpon` 包版本为 74（本地 PLOAMd/AES 修复 + 原厂式 MBI 恢复）。

## 二、未迁入

- MBI 首故障快照、250ms 预故障环形观测、PON RX 环水位与 GDM2 丢包采样仍只保留在旧 `main`；其中环/GDM2 采样依赖 PonWrt 的 951，未迁入。

## 三、待办

- 编译重建后的 `main` 后实机核对 PLOAMd/AES 与 MBI RX 保持 O5 恢复路径。
- 下次 MBI 卡死时保留日志，重点确认软复位后 O5/分配状态是否保留、PPPoE 是否不中断。
- 新增优化按规范追加一行。
