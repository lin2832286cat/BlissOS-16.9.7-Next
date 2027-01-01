# BlissOS 16.9.7 Next

基于 **BlissOS 16.9.7（Android 13，x86_64，20241011 官方构建）** 的定制版本。

## 版本

`BlissOS-A-fixed.v30.15_i075-mesa26.0.8-cncompat-fixer-v17`

| 字段 | 含义 |
|---|---|
| `v30.15_i075` | initrd 插件化底座（函数劫持 + 8 库 11 插件 6 钩子，80+ 补丁） |
| `mesa26.0.8` | GPU 驱动（Mesa 26.0.8） |
| `cncompat` | 中文应用兼容 |
| `fixer` | ARM 转译层（**libndk_translation 0.2.3 + libndk_fixer**，arm32 + arm64 双 ABI） |
| `v17` | ISO 第 17 代 |

## 启动底座

本版本的 initrd 启动底座（`v30.15_i075`）源码在独立仓库维护：

👉 **[bliss-base](https://github.com/lin2832286cat/bliss-base)** — BlissOS 启动底座（函数劫持 + 插件化架构）

- **用意**：官方 `init` 脚本在定制中膨胀失控（12KB → 88KB），底座用「函数劫持」把 80+ 补丁收敛进独立的 `/bliss` 目录，官方 `init` 只加 3 处 `source /bliss/bliss.sh`，后期只维护 `/bliss` 一个目录；
- **内容**：底座源码（5 主脚本 + 8 库 + 11 插件 + 6 钩子）、构建脚本、init 接入点，以及架构 / 修补记录 / 铁律 / 可移植性 / ARM64 转译层 5 篇文档。

本仓库是**定制版本的项目主页**；底座源码的独立分发、版本管理与文档见 [bliss-base](https://github.com/lin2832286cat/bliss-base)。

## 为什么会修补

BlissOS 16.9.7 官方版在实机上存在一系列问题，本版本围绕「让系统真正可用」逐层修补：

1. **启动底座**：官方 init 脚本在定制过程中膨胀失控（12KB → 88KB），每改一处都要翻遍整个脚本。
   重构为「函数劫持 + 插件化」，官方 init 只加 3 行接入点，后期只维护独立的 `/bliss` 目录。

2. **GPU 驱动**：官方 Mesa 版本在虚拟/实机上找不到 OpenGL ES，交叉编译 Mesa 26.0.8 并同源化 7 个库。

3. **中文应用兼容**：BlissOS 16.9.7 的 linkerconfig 把 `/system/lib64/arm64` 混入 x86_64 的 sphal
   namespace，导致大批应用 `gralloc-mapper missing` 崩溃；修复为二进制等长替换（`arm64`→`armzz`，等价官方 revert 58c81f6）。

4. **ARM 转译层**：x86_64 系统要跑 arm 应用必须有 native bridge。本版本使用 **libndk_translation 0.2.3
   （旧引擎）+ libndk_fixer**（包名白名单 + SIGSEGV 拦截 + 32 位透明版），是**换新转译引擎前**的
   双 ABI（arm32 + arm64）基线版本。

5. **外设驱动**：外置 AIC8800 蓝牙（`chip_mcu_id=1` 修订版）需 legacy-mcu1 驱动 + SDK V3 固件才能初始化。

6. **日志落盘**：live/本地模式的崩溃日志（tombstone/dropbox）此前开机后即停止同步，改为持续落盘以便取证。

7. **内核 root 方案**：原版 BlissOS 16.9.7 使用 KernelSU 内核 + 旧管理器，本版本替换为
   **SukiSU Ultra 内核 + 最新管理器**。SukiSU Ultra 是 KernelSU 的社区增强分支，内置 KPM（内核补丁模块）+
   Zygisk + Magic Mount，对**非 GKI 内核**兼容性更好——而 BlissOS 16.9.7 正是非 GKI 内核。

## 转译层说明（重要）

本版本（v17）的转译层是 **旧引擎 libndk_translation 0.2.3 + libndk_fixer**，支持 arm32 + arm64。
后续版本换用了新引擎（Digitalis / AOTC-NG），不再保留 arm32 兼容。**v17 是换引擎前最后一个双 ABI 基线。**

## 相关仓库与下载

本定制版本由以下独立仓库组成，各自维护：

| 仓库 | 定位 | 发行版下载 |
|---|---|---|
| [bliss-base](https://github.com/lin2832286cat/bliss-base) | 启动底座源码（函数劫持 + 插件化） | 源码仓库 |
| [sukisu-ultra-blissos-kernel](https://github.com/lin2832286cat/sukisu-ultra-blissos-kernel) | SukiSU Ultra 内核（6.1.112-gloria-xanmod1） | [kernel.img](https://github.com/lin2832286cat/sukisu-ultra-blissos-kernel/releases/download/v1.0.0/kernel.img) |
| [sukisu-ultra-blissos-driver-modules](https://github.com/lin2832286cat/sukisu-ultra-blissos-driver-modules) | 驱动模块集（3562 个 .ko，支持单文件获取） | [modules-6.1.112-gloria-xanmod1.tar.gz](https://github.com/lin2832286cat/sukisu-ultra-blissos-driver-modules/releases/download/v1.0.0/modules-6.1.112-gloria-xanmod1.tar.gz) |

### 本仓库文件

| 文件 | 说明 |
|---|---|
| [README.md](README.md) | 本说明 |
| [CHANGELOG.md](CHANGELOG.md) | 变更记录 |
| [LICENSE](LICENSE) | GPL-3.0 |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | 第三方组件声明 |

## 许可证

底座脚本 GPL-3.0；AOSP 组件 Apache-2.0；Android-Generic Project GPL-2.0。
`libndk_translation` 为 Google 专有再分发组件，仅限个人使用，未获商业许可不得公开/商用分发。
