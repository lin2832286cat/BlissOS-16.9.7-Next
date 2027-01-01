# 变更记录

## v17 (2026-11-23)

**换新转译引擎前最后一个双 ABI（arm32 + arm64）基线版本。**

版本号：`BlissOS-A-fixed.v30.15_i075-mesa26.0.8-cncompat-fixer-v17`

### 组成

| 层 | 内容 |
|---|---|
| 底座 | v30.15 i075（函数劫持 + 插件化，80+ 补丁） |
| GPU | Mesa 26.0.8 |
| 中文兼容 | cncompat |
| 转译层 | libndk_translation 0.2.3 + libndk_fixer（arm32 + arm64 双 ABI） |

### 本版改动（相对 v16）

- 新增 live/本地模式崩溃日志持续落盘（tombstone / dropbox 每 120s 同步直到关机）
- 新增关机双保险落盘（守护循环检测 + bliss_final 关机钩子）
- 修复 logcat 双写

### 继承自 v14 的修复

- gralloc arm64 污染：`/system/lib64/arm64` 混入 sphal namespace → `arm64`→`armzz` 等长替换 7 处（等价官方 revert 58c81f6）
- AIC8800 蓝牙：legacy-mcu1 驱动 + SDK V3 固件

### 已知问题（换引擎动机）

| 应用 | ABI | 问题 |
|---|---|---|
| 象棋 | arm32 | libndk_fixer 32 位 hook 干扰 JNI_OnLoad |
| 小红书 | arm64 | 旧引擎 W^X 处理 bug |
| 快手 | arm64 | 旧引擎 SIGABRT |
| 闲鱼 | arm64 | ANR |

后续 v18 / v19 换用新引擎（Digitalis / AOTC-NG），失去 arm32 兼容。
