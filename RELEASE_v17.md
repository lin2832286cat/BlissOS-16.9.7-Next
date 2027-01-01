# BlissOS 16.9.7 Next — v17 发行版说明

> ⚠️ **【测试版本 Test Build】** 本版本为测试版，仅供个人学习、研究与内部测试使用，**非稳定正式版**。
> **版本标识**：`BlissOS-A-fixed.v30.15_i075-mesa26.0.8-cncompat-fixer-v17`
> **构建时间**：2026-11-23 00:19
> **镜像大小**：4,128,505,856 字节（约 4.13 GB）
> **基底系统**：BlissOS 16.9.7（Android 13，x86_64，20241011 官方构建）

---

## 零、分卷下载与合并（必读）

镜像超过 GitHub 单文件 2 GB 上限，已按 1900 MB 切成 **3 个分卷**。请下载全部 3 个分卷后合并：

| 分卷 | 大小 | 说明 |
|---|---|---|
| `BlissOS-16.9.7-Next-v17.iso.part00` | 1,992,294,400 字节（1.86 GiB） | 第 1 卷 |
| `BlissOS-16.9.7-Next-v17.iso.part01` | 1,992,294,400 字节（1.86 GiB） | 第 2 卷 |
| `BlissOS-16.9.7-Next-v17.iso.part02` | 143,917,056 字节（137 MiB） | 第 3 卷 |

**合并命令**（在三个分卷所在目录执行）：

- **Windows（CMD）**：
  ```bat
  copy /b BlissOS-16.9.7-Next-v17.iso.part00 + BlissOS-16.9.7-Next-v17.iso.part01 + BlissOS-16.9.7-Next-v17.iso.part02 BlissOS-16.9.7-Next-v17.iso
  ```
- **Linux / macOS / WSL**：
  ```bash
  cat BlissOS-16.9.7-Next-v17.iso.part00 BlissOS-16.9.7-Next-v17.iso.part01 BlissOS-16.9.7-Next-v17.iso.part02 > BlissOS-16.9.7-Next-v17.iso
  ```

**合并后校验（SHA256）**，确保下载完整、合并无损：

```
80db22083ab5bfb74fb1454c41da378760d9630b07dc6c62e7f35371ba7cf2f6  BlissOS-16.9.7-Next-v17.iso
```

> 校验方法：Windows 用 `certutil -hashfile BlissOS-16.9.7-Next-v17.iso SHA256`；Linux/macOS 用 `sha256sum BlissOS-16.9.7-Next-v17.iso`。
> 只要合并后的 SHA256 与上面一致，即可正常刷入使用。

---

## 一、版本号逐字段解析

```
BlissOS-A-fixed.v30.15_i075-mesa26.0.8-cncompat-fixer-v17
└─ BlissOS-A-fixed   定制版标识（BlissOS 16.9.7 官方 ISO 为基础）
   ├─ v30.15         底座版本（initrd 插件化底座迭代到 v30.15）
   ├─ i075           底座第 75 次迭代（i048→i075 函数劫持 + 插件化底座）
   ├─ mesa26.0.8     GPU 驱动（Mesa 26.0.8 交叉编译，1102/1102 成功）
   ├─ cncompat       中文应用兼容层
   ├─ fixer          转译层（libndk_fixer 原生桥）
   └─ v17            ISO 第 17 代（换转译引擎前的最后双 ABI 基线）
```

---

## 二、五大组成与详细修补内容

### ① 底座层 v30.15 i075（最大的一块）

| 阶段 | 关键修补 | 结论 |
|---|---|---|
| 重构动机 | 官方 init 膨胀 12336B → 88384B，70+ F 补丁硬编码失控 | 定「官方 init 只加 3 点 source，/bliss 独立」铁律 |
| 方案 A 函数劫持 | 覆盖 `try_mount` / `check_root` / `mount_data` | 官方 init 回归 455 行，只多 15 行 |
| i048~i051 | selfid 版本体系 + 插件化 + 寻址 | 补 F10/F28 黑匣子遗漏 |
| i057 卡 logo | 前 6 轮 initrd 臆测全错 | ★ 真根因 F141：70-nofbe 注释 init_user0 → /data/user_de/0 缺失 |
| i059~i072 | 蓝牙/WiFi 自适应分发 | WiFi 11-06 彻底修好 |
| i073~i075 | 日志 6 环成套 + 收尾 | 常驻 writer 预打开 fd 跨 switch_root |

底座核心 = **函数劫持 + 插件化**，把 100+ 个 F 补丁（F1~F141）收敛进独立 `/bliss` 目录：
- `lib/` 8 个核心库（00-core → 90-hijack 劫持框架）
- `plugins/` 11 个插件（10-bootsrc → 90-install）
- `hooks/` 6 个生命周期钩子

### ② GPU 层 mesa26.0.8

- Mesa 26.0.8 交叉编译 **1102/1102 全部成功**；
- 全套 7 库同源编译（修复「混版」导致 SurfaceFlinger 找不到 OpenGL ES 的问题）。

### ③ 中文兼容层 cncompat + 系统级修复

| 修补 | 根因 | 结论 |
|---|---|---|
| gralloc-mapper missing | BlissOS 16.9.7 linkerconfig 把 `/system/lib64/arm64` 混进 x86_64 sphal namespace | 二进制等长替换 `arm64` → `armzz`（7 处，等价官方 revert 58c81f6） |
| AIC8800 蓝牙 | 芯片 `chip_mcu_id=1` 修订版，main 驱动缺 MCU1 cache fix | 重编 legacy-mcu1 `aic_load_fw.ko` + 换 SDK V3 固件 |

### ④ 音视频解码器修补（mydv 视频播放根治）

**现象**：mydv 等播放器无法播放视频（黑屏/崩溃）。

**根因链**（视频轨 + 音频轨两条独立链路同时坏）：

| 轨道 | 默认解码器 | 失败原因 |
|---|---|---|
| 视频 H.264 | `c2.android.avc.decoder`（AOSP 软解） | 崩溃：`gralloc-mapper is missing` |
| 音频 AAC | `OMX.ffmpeg.aac.decoder`（FFMPEG 软解） | 未注册：`media_codecs_ffmpeg.xml` 的 `<Limit>` 标签位置错误（44/45/49/50 行） |

**`gralloc-mapper is missing` 的真根因（治本定位）**：

BlissOS 16.9.7 的 linkerconfig 把 `/system/lib64/arm64` 混进 x86_64 的 sphal namespace → x86 HAL 加载到 arm64 的 libcutils → `libbase.so is for EM_AARCH64 instead of EM_X86_64` → `gralloc-mapper is missing`。这是 BlissOS 官方已知 bug（官方 revert `58c81f6` 移除 arm64）。

**修复（v14 落地、v17 继承）**：

- 二进制等长替换 `arm64` → `armzz`（7 处，等价官方 revert `58c81f6`），让 gralloc4 mapper 正确注册 `instance 'default'` → 视频软解（`c2.android.avc.decoder`）恢复；
- 备选绕开方案（未采用，均为治标）：`FFMPEG_CODEC2_PREFER=1` 强制 FFMPEG codec2 解码、修 ffmpeg XML 的 `<Limit>` 标签——最终选择治本（修 gralloc 本身，让所有软件都能软解）。

**关联：相机 HAL（未进 v17，待立项）**：

- 后置摄像头（YUYV-only）被 external camera HAL 的 MJPG-only 限制拒绝 → 第三方 app 报 `No rear-facing camera detected`；
- 根治需重编 external camera HAL 加 YUYV 支持。

### ⑤ 转译层 fixer（换引擎前的最后形态）

```
libndk_translation 0.2.3（旧引擎，Android 11/12 时代，arm32 + arm64 双支持）
  + libndk_fixer（Slappy826/libndk-fixer 改造：包名白名单 小红书/快手/抖音
                + SIGSEGV 拦截 + 32 位透明版）
```

**已知崩溃图谱**（这是后续换引擎的直接动机）：

| 崩溃软件 | ABI | 崩溃点 | 根因 |
|---|---|---|---|
| 象棋 `com.gnik.xiangqi.pro` | arm32 | libndk_fixer.so，Bad 'JNI_OnLoad' call | fixer 32 位 hook 干扰 JNI_OnLoad |
| 小红书 `com.xingin.xhs` | arm64 | libndk_translation.so，W^X 处理 bug | 旧引擎缺陷 |
| 快手 `com.smile.gifmaker` | arm64 | libndk_translation.so SIGABRT | 旧引擎缺陷 |
| 闲鱼 `com.taobao.idlefish` | arm64 | ANR | 旧引擎卡死 |
| 抖音（极速版）`com.ss.android.ugc.livelite` | arm64 | libsm_loader.so 加固壳 SIGABRT | 字节跳动 SO 加固壳 + 旧引擎冲突 |

### ⑥ 日志落盘（v17 这一代的收尾改动）

v16 → v17 的核心 diff = **live/本地崩溃日志持续落盘**：
- 守护 `boot_completed` 后不再 `exit 0`，改每 120s 同步 tombstone/dropbox 直到关机；
- 关机时双保险落盘（守护循环检测 `sys.powerctl` + `bliss_final` 关机钩子）。

> 这一代改动的目的，恰恰是为了抓后续换引擎后的崩溃证据——v17 是"把取证能力补全"的最后一块。

### ⑦ 内核 root 方案

原版 BlissOS 16.9.7 使用 KernelSU 内核 + 旧管理器，本版本替换为 **SukiSU Ultra 内核 + 最新管理器**：
- SukiSU Ultra 是 KernelSU 的社区增强分支，内置 KPM + Zygisk + Magic Mount；
- 对**非 GKI 内核**兼容性更好，而 BlissOS 16.9.7 正是非 GKI 内核。

---

## 三、下一步待定计划

### 核心待决：转译引擎换代（这是项目当前最大的坎）

v17 的旧引擎（libndk_translation 0.2.3）对加固壳类应用（抖音 libsm_loader、闲鱼 libsgmainso）**先天无解**，历史判断已明确「必须换引擎」。两条路线：

| 路线 | 引擎 | 状态 | 待定问题 |
|---|---|---|---|
| Digitalis（JIT） | A16 开源 fork，纯 arm64 | 撞 `x0=0x10006` JNI 桥接错位（jobject handle 泄漏到 JNIEnv\* 位置），六轮证伪未闭环 | 是否深挖 `guest_jni_trampolines.cc` 的 jobject 错位 |
| AOTC-NG（AOT） | ScarletNX 静态预编译 + JIT 补编 | 避开 jobject bug，但撞 JIT 补编空指针（闲鱼 libsgmainso 匿名页）+ HLE 阻塞 ANR（小红书）+ libv8 加载失败（红果） | 官方只验证 A16/A17，A13 未测；群主"JIT 不完整，83/120" |

### 已排定的小修补（引擎无关，可独立推进）

1. **SELinux unlabeled**：`libaotc.so` + `aotc/guest/` 目录需打标签（`debugfs ea_set` 直写 `security.selinux`），消除 `avc denied`、zygote 首次 dlopen not found、crash_dump 写 0 字节 `.lost`；
2. **红果 libv8**：`[LOAD] FAIL` 被 logcat 截断，需重抓完整 dlopen 错误后定补依赖还是改 loader；
3. **日志采集完整性**：底座植入独立进程 crashd（`setsid` 脱离 zygote 进程组 + `logcat -b all`），解决热重启时 logcat 断流问题。

---

## 四、许可证与合规声明

| 组件 | 许可证 |
|---|---|
| 底座脚本 | GPL-3.0 |
| AOSP 组件 | Apache-2.0 |
| Android-Generic Project | GPL-2.0 |
| SukiSU Ultra | GPL-3.0（内核 GPL-2.0） |
| **libndk_translation** | ⚠️ **Google 专有再分发组件** |

> **合规提示**：本镜像含 `libndk_translation`（Native Bridge 专有组件），按 BlissOS 官方许可页规定，**仅供个人/内部使用，未获商业许可不得公开/商用分发**。

---

## 五、相关仓库

| 仓库 | 定位 |
|---|---|
| [bliss-base](https://github.com/lin2832286cat/bliss-base) | 启动底座源码 |
| [sukisu-ultra-blissos-kernel](https://github.com/lin2832286cat/sukisu-ultra-blissos-kernel) | SukiSU Ultra 内核（kernel.img） |
| [sukisu-ultra-blissos-driver-modules](https://github.com/lin2832286cat/sukisu-ultra-blissos-driver-modules) | 驱动模块集（3562 个 .ko） |
